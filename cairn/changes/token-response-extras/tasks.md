---
cairn: tasks
change: token-response-extras
---

- [ ] Add the flattened `extras: BTreeMap<String, serde_json::Value>` to `Oauth20AccessTokenSuccessParams`
- [ ] Replace the derived `Debug` with one redacting every extra value, keys shown
- [ ] Check the lenient parsing (missing `token_type`, string `expires_in`) still holds through the flattened deserializer
- [ ] Tests: extras collected as sent, typed members kept out of the extras, empty extras, redacted debug rendering, serialization round trip
- [ ] CHANGELOG entry (breaking: new public field)
- [ ] Fold the delta into spec/token-lifecycle.md, log, archive
