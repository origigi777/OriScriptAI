# Changelog

## 2.5.5 — public publication copy

- Find: live search, exact per-section counts and navigation, including Hebrew and literal punctuation.
- Stop Load: same-session engine cancellation, targeted request-ID fallback where supported, and diagnostic messages.
- Data preview: retry alternative read-only modes if the last successful mode fails.
- AI streaming: complete on explicit SSE or native NDJSON terminal markers.
- Retained the original AMD dependency layout and filenames from 2.5.1.
- Removed the deployment-specific HTTP allowlist entry from public code; private deployments may configure their own approved origins.
- Live Qlik integration remains unverified.
