---
cairn: change
id: token-response-extras
status: draft
created: 2026-12-16
---

# Token response extras

## Why

RFC 6749 section 5.1 lets a token response carry members beyond the ones it explicitly defines, and providers use that: OpenID Connect adds
`id_token` (Core 1.0 section 3.1.3.3), Microsoft Entra adds `ext_expires_in`. The success params deserialize the RFC 6749 members only and
drop the rest, so a consumer reading the ID token Entra returns on a code exchange parses the body a second time, outside the crate.

## What

`Oauth20AccessTokenSuccessParams` gains `extras: BTreeMap<String, serde_json::Value>`, flattened, collecting every member the typed fields
do not name, each value as sent. It is empty when the server sent none.

An extra can carry a token the crate cannot name in advance (`id_token` is one), so the derived `Debug` is replaced by a hand-written one:
the typed fields render as today, their secrets through the secrecy wrappers, and the extras render their keys with every value redacted.
Serializing the params (the `String` conversion, which already exposes the access and refresh tokens) writes the extras back out.

Breaks: every field is public and the struct is not `#[non_exhaustive]`, so a struct literal gains a field.

## Alternatives considered

- A typed `id_token: Option<SecretString>`: precise and redacted by its type, but it brings an OpenID Connect member into an OAuth 2.0
  crate, and every other provider member stays dropped.
- A type parameter for the extras (`Oauth20AccessTokenSuccessParams<E = ()>`): the caller picks the shape and its secrecy, but the parameter
  spreads into the result type of every coroutine returning the params.

## Out of scope

- Decoding or validating the ID token: OpenID Connect, not OAuth 2.0.
- Extras on the request params.
