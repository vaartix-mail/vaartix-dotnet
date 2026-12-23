# Changelog

## Unreleased

- `Emails.ListAsync(ListEmailsOptions)`: filter the email list by `Tag` (`name` or `name:value`), `DomainId`,
  `Since` / `Until` (a date, an ISO 8601 time with a zone, a `DateOnly` or a `DateTimeOffset`) and `Traffic`
  (`EmailTraffic.Marketing` or `EmailTraffic.Transactional`), plus the existing API filters `Status`, `Search`,
  `Days` and `ApiKeyId`. `ListAsync(limit, before)` still works.

## 0.1.0

- First release: send (with idempotency keys, scheduling, tags, attachments and open/click tracking),
  batch send, get, list and cancel emails, update domain tracking defaults, manage webhook
  endpoints and deliveries, and `WebhookVerifier` (Standard Webhooks, fixed-time comparison),
  including the receiving server's reply (`diagnosticCode`) for delays and bounces.
