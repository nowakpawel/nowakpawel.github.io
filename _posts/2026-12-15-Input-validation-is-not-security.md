---
layout: post
title: "Night 1: Input validation is not security"
date: 2026-12-15
categories: [AppSec, SecureLedger]
tags: [input-validation, spring-boot, owasp, race-condition, rfc-9457]
description:  Eight curl requests against a naive Spring Boot API. Five got in, two crashed it. Then twenty arrived at once.
---

> **The short version**
>
> - **Tested:** `POST /api/transfers` in SecureLedger, my Spring Boot learning API. Eight hand-crafted curl requests that skip the HTML form, against my own local instance.
> - **What broke:** 5 of 8 accepted (amount over the UI limit, negative, over the balance, to self, zero). 2 crashed with HTTP 500 (unknown accounts). 1 rejected, by the JSON parser only.
> - **The fix:** Bean Validation on the DTO, business rules in the service, one `@RestControllerAdvice` returning RFC 9457 problem details (404/422, no internals). Five `MockMvc` tests.
> - **Still open:** a race condition (CWE-362). 20 parallel transfers of 100 all returned 200, balance dropped by 200. Plus no authentication and no object-level authorization.
> - **Code:** [vulnerable](https://github.com/nowakpawel/AppSec/tree/ch1-vulnerable/secureledger) · [fixed](https://github.com/nowakpawel/AppSec/tree/ch1-fixed/secureledger) · [diff](https://github.com/nowakpawel/AppSec/compare/ch1-vulnerable...ch1-fixed)
{: .prompt-info }

*This is the first night of a series. I'm learning application security by building SecureLedger, a small banking-style REST API, one chapter at a time: build it vulnerable, attack it, fix it, prove the fix, write down what is still in there. Every number below is real.*

---

## The form

The form said 500 was the limit.

It had a small field for the amount. Its JavaScript allowed 0.01 to 500 and locked the account IDs, so you couldn't change them. In a browser, as a normal user, everything looked protected.

Everyone believes the form.

Behind it there was one endpoint:

```text
POST /api/transfers
Content-Type: application/json

{"fromId": 1, "toId": 2, "amount": 100}
```

The endpoint never sees the form. It sees text. An HTTP request is just text over TCP, and the server can't tell whether a browser, curl or a script wrote it. The body, the headers, the cookies, the path. Whoever is on the other side controls all of it.

The form's limits were never a lock. They were a sign on the door.

## Eight knocks

I closed the browser and opened a terminal. Just curl and my own local instance.

Eight requests. One at a time.

| Attack | Naive version | Fixed version |
| --- | --- | --- |
| Amount above the limit (900) | 200, money moved | 422 |
| Negative amount (-500) | 200, money flowed **backwards** | 400 |
| Amount above the balance (10000) | 200, balance went to -9400 | 422**\*** |
| Transfer to self | 200, accepted | 422 |
| Zero amount | 200, accepted | 400 |
| Unknown source account | **500** | 404 |
| Unknown destination account | **500** | 404 |
| Non-numeric amount ("abc") | 400 | 400 |

**\***Rejected by the per-transfer limit, not by the funds check. More on that below.

Five doors opened. They shouldn't have.

A negative amount didn't fail. It reversed. Money went from the destination back to the source, and the API said 200 OK.

Two requests asked for accounts that don't exist. The server didn't refuse them. It fell over: a 500, an unhandled exception from deep inside.

The quiet one was a transfer of 10000, far more than the account held. The server said 200 OK, politely. I checked the balance.

-9400.

Money that never existed had left. Nobody stopped it. Nobody even asked.

Only one request was refused: "abc" as an amount. Not by any logic of mine. The JSON parser refused it because it isn't a number. Everything else was valid JSON. All of it was meaningless as a banking operation.

## What was missing

There are three kinds of checks a request has to pass:

1. **Syntactic**: is it well-formed? (the parser already did this for "abc")
2. **Semantic**: does it make business sense? (positive amount, within limits, accounts differ and exist, sufficient funds)
3. **Authorization**: is *this caller* allowed to do this to *this account*?

My API had only the first, and only by accident. This night fixes the first two. The third is for nights 2 and 3.

## Building walls

**The DTO: stateless rules, checked before any business code runs.**

```java
public record TransferRequest(
    @NotNull @Positive Long fromId,
    @NotNull @Positive Long toId,
    @NotNull @DecimalMin("0.01") @Digits(integer = 12, fraction = 2) BigDecimal amount) {}
```

**The service: rules that need data or configuration.**

```java
if (req.fromId().equals(req.toId()))
    throw new InvalidTransferException("Source and destination must differ");
if (req.amount().compareTo(LIMIT) > 0)
    throw new InvalidTransferException("Amount exceeds the per-transfer limit");
// ...
if (from.getBalance().compareTo(req.amount()) < 0)
    throw new InvalidTransferException("Insufficient funds");
```

**One guard at the gate.** Those 500s were wrong for two reasons. A missing account is the client's mistake, not a server fault. And every 500 lands in error metrics and alerting, so a stranger can fill your dashboards with noise.

Now a single `@RestControllerAdvice` maps domain errors to 404 and 422 using [RFC9457](https://www.rfc-editor.org/info/rfc9457/) problem details. The catch-all handler logs the full exception on the server and tells the client only "Unexpected error".

It writes everything down. It tells strangers nothing.

The whole fix touches six source files and one test class.

## Checking the locks

Five `MockMvc` tests cover the rules. Three of them also assert *why* a request was rejected, not only the status code. The attack script is committed together with its recorded output against the fixed version.

I sent the eight requests again. Every door was locked.

## The lock that lied

There are nights when a correct answer looks exactly like a wrong one.

I sent 10000 against a balance of 1000 and got a 422. I almost wrote it down as "funds rule works".

Then I read the response body.

"Amount exceeds the per-transfer limit."

The limit rule fired first. The funds rule never ran. The door was locked, but not by the lock I was testing. I fixed the test by draining the account with legal transfers, then sending one more.

The same thing happened in a smaller way with my own typos. A stray quote, a misplaced bracket. The JSON parser returned 400, and for a moment it looked like validation worked. It tested nothing.

Now I check why a request was rejected. Not whether. Why.

## Twenty at once

Then I sent twenty requests at the same moment. Twenty transfers of 100, from an account holding 1000.

Ten should have gone through. Ten should have been refused. The balance should have been 0.

Twenty answers came back. 200. 200. 200. Twenty times.

The balance dropped by only 200.

Eighteen transfers were confirmed to the client and never happened. Every request read the same balance, computed its own result and wrote it back. The last write won. The others disappeared without a sound.

This is a lost update, a race condition ([CWE-362](https://cwe.mitre.org/data/definitions/362.html)). The check-then-write logic is correct for one visitor at a time. It is broken for twenty arriving together. Input validation can't see it, because every single request is valid.

The walls hold against one visitor. They don't hold against twenty.

It's still in there. I wrote down where: [findings.md](https://github.com/nowakpawel/AppSec/blob/ch1-fixed/secureledger/docs/ch1/findings.md). Two more things are written down next to it:

- **No authentication.** Anyone can call the API.
- **No object-level authorization (BOLA/IDOR).** Any caller can move money out of any account.

## Night 2

Anyone can still walk in. Next time I find out who they are.

**Chapter 2: Identity.** Keycloak, OAuth 2.0/OIDC, and the Authorization Code flow with PKCE, which closes Finding 1.
