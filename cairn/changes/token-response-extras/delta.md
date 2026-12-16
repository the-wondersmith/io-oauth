---
cairn: delta
change: token-response-extras
---

## ADDED Requirements

## MODIFIED Requirements

### Requirement: Token response

The token endpoint response SHALL parse into either the success params (access token, token type, lifetime, refresh token, granted scope,
and every other member as an extra, kept as sent) or the error params (code, description, URI). A response is a value, not an error: an
OAuth-level rejection SHALL reach the caller as parsed error params not as a transport failure.

### Requirement: Secret handling

Secret-bearing values (client secret, issued tokens, device code, signed assertion, CSRF state) SHALL be carried in secrecy wrappers, so
that a debug rendering never prints them and exposure is an explicit call. A token response extra SHALL count as secret-bearing: a debug
rendering of the success params SHALL print each extra's name and never its value. Request params carrying a secret SHALL NOT implement
`Display`: their form body SHALL come from an explicit body builder. A coroutine's debug rendering SHALL NOT print the request it holds.

## REMOVED Requirements
