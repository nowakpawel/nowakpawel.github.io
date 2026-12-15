---
layout: post
title: "Input validation is not security: eight attacks on a naive Spring Boot API"
date: 2026-12-15
categories: [AppSec, SecureLedger]
tags: [input-validation, spring-boot, owasp, race-condition, rfc-9457]
---

The form said 500 is the limit. The API didn't care.
I'm building **SecureLedger**, a small banking-style REST API, to learn application security by doing it. Each chapter follows the same loop: built it vulnerable, attack it, fix it, prove the fix with tests, write it up.<br>
This is chapter 1: web boundaries and untrusted input. 
Code: [vulnerable version](https://github.com/nowakpawel/AppSec/tree/ch1-vulnerable/secureledger) ·
[fixed version](https://github.com/nowakpawel/AppSec/tree/ch1-fixed/secureledger) ·
[diff between them](https://github.com/nowakpawel/AppSec/compare/ch1-vulnerable...ch1-fixed)

## The setup
One endpoint moves money between accounts:

```http
POST /api/transfers
Content-Type: application/json

{"fromId": 1, "toId": 2, "amount": 100}
```

There is also small HTML form. Its JavaScript limits the amount to 0.01-500 and locks the account IDs. As a normal user in a browser, everything looks protected.

## The axiom
An HTTP request is just text over TCP. The server can't tell whether a browser, curl, or a script produces it. Everything the client sends (body, headers, cookies, the URL path) is attacker-controlled. The form's limits are a UX feature, not a security control. 

## Eight attacks, no browser
I attacked the API with curl against my own local instance. The result:

| Attack | Naive version | Fixed version |
| --- | --- | --- |
| Amount above the limit (900) | 200, money moved | 422 |
| Negative amount (-500) | 200, money flowed **backwards** | 400 |
| Amount above the balance (1000) | 200, balance went to -9400 | 422**\*** |
| Transfer to self | 200, accepted | 422 |
| Zero amount | 200, accepted | 400 |
| Unknown source account | **500** | 404 |
| Unknown destination account | **500** | 404 |
| Non-numeric amount ("abc") | 400 | 400 |

**\***Rejected by the per-transfer limit, not by the funds check. More on that below.<br>
Five attacks were accepted, two crashed with unhandled exceptions, and only one was rejected, by the JSON parser rather than any logic of mine. 

## Three kinds of validation
1. **Syntactic**: is it well formatted? (the parser already did this for "abc")
2. **Semantic**: does it make business sense? (positive amount, within limits, accounts differ and exists, sufficient funds)
3. **Authorization**: is _this caller_ allowed to do this to _this account_?

This chapter fixes the first two. The third is the subject of chapter _2_ and _3_.

## The fix. Layer by Layer
**DTO: stateless rules, checked before any business code runs.**

```Java
public record TransferRequest(
    @NotNull @Positive Long fromId,
    @NotNull @Positive Long toId,
    @NotNull @DecimalMin("0.01") @Digits(integer = 12, fraction = 2) BigDecimal amount) {}
)
```

**Service: rules that need data or configuration.**

```Java
if (req.fromId().equals(req.toId()))
    throw new InvalidTransferException("Source and destination must differ");
if (req.amount().compareTo(LIMIT) > 0)
    throw new InvalidTransferException("Amount exceeds the per-transfer limit");
// ...
if (from.getBalance().compareTo(req.amount()) < 0)
    throw new InvalidTransferException("Insufficient funds");
```

**One central error handler**. An unhandled exception returned a 500. That's wrong for two reasons. A missing account is a client error, not a server fault. And a 500 fills error metrics and alerting with noise an attacker controls.
<br>
Now a single `@RestControllerAdvice` maps domain errors to 404 and 422 using [RFC9457](https://www.rfc-editor.org/info/rfc9457/) problem details. The catch-all handler logs the full exception server-side and tells the client only "Unexpected error". Detail goes to the log. The minimum goes to the caller.

The whole fix touches six source files and one test class.

## Proof
Five `MockMvc` tests cover the rules. Three of them also assert the _reason_ for the rejection, not only status code.
The attack script is committed together with its recorded output against the fixed version.

## What I got wrong along the way
Two mistakes worth sharing. Both would have produced convincing, but false evidence.
- **My "overdraw" attack tested the wrong rule**. I sent 10000 against a balance of 1000, got `422`, and almost recorded it as "funds rule works".
<br>
The response body said "Amount exceeds the per-transfer limit". The limit rule fired first. The funds rule never ran. I fixed it by draining the account with the legal transfers, then sending one more.<br> 
Lesson: **check why request was rejected, not only that it was.**   

- **Typos in my own attack payloads**(a stray quote, misplaced bracket) returned `400` from the JSON parser. It looked like "validation works". It tested nothing.

## What validation did NOT fixed
After the fix, I fired 20 parallel transfers of 100 from an account holding 1000.

- Expected: 10 succeed, 10 refused, and balance 0.
- Observed: **all 20 returned HTTP 200, and the balance dropped by only 200**.

Eighteen transfers were acknowledged to the client but never applied. This is a lost update. Parallel requests read the same balance, each computes its own result, and the last write wins. The check-then-write logic is correct for one request at a time and broken under concurrency. It's a business logic flaw (CWE-362), invisible to input validation, and not fixed in this chapter.

It's documented in [findings.md](https://github.com/nowakpawel/AppSec/blob/ch1-fixed/secureledger/docs/ch1/findings.md) along with two other open findings:
- **No authentication**. Anyone can call the API.
- **No object-level authorization (BOLA/IDOR)**. Any caller can move money out of any account.


## Next
**Chapter 2: Identity.**<br>
Keycloak, OAuth 2.0/OIDC, and the Authorization Code flow with PKCE, which closes Finding 1.  