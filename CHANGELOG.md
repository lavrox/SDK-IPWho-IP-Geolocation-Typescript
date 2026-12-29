# Changelog

## [3.0.0] (unreleased)

- Breaking: send API keys in `Authorization: Bearer`. Custom gateways configured through `baseUrl` must accept that header.
- Parse flat and legacy nested bulk results, including partial failures and null currency.
- Apply request timeouts through response-body reads and redact API keys from SDK diagnostics and bulk messages.
- Reject malformed response envelopes and rows with `APIResponseError`.

## [2.0.0] - 2026-08-15

- Breaking: `IPWhoClient` with `lookup` / `me` / `bulk` matching api.ipwho.org
- Full `IpGeoResponse` instead of v1 `getLocation` / `getIp` getters
