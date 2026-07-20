# HTTP QUERY (RFC 10008) — ecosystem adoption tracker

Tracking adoption of the [HTTP QUERY method](https://www.rfc-editor.org/rfc/rfc10008.html) (RFC 10008 — Proposed Standard; IANA-registered, safe + idempotent) across the web ecosystem.

QUERY is a safe, idempotent, cacheable method carrying a request body whose content defines the query — the missing middle between GET (no body, URL-length-bound) and POST-as-read (unsafe, uncacheable).

## Specs & standards positions
- WHATWG Fetch — integration (method normalization, CORS, caching): [whatwg/fetch#1938](https://github.com/whatwg/fetch/issues/1938)
- WHATWG HTML — declarative `<form method="query">`: [whatwg/html#12594](https://github.com/whatwg/html/issues/12594)
- Mozilla standards position: [mozilla/standards-positions#1430](https://github.com/mozilla/standards-positions/issues/1430)
- WebKit standards position: [WebKit/standards-positions#692](https://github.com/WebKit/standards-positions/issues/692)
- IETF — RFC 10008; WG tracking label [`query-method`](https://github.com/httpwg/http-extensions/labels/query-method)

## Clients
- Node.js **undici** (the `fetch` implementation for Node): [#5459](https://github.com/nodejs/undici/pull/5459) (support) · [#5454](https://github.com/nodejs/undici/issues/5454) (request)
- Rust `http` crate — `Method::QUERY` constant: [hyperium/http#847](https://github.com/hyperium/http/issues/847)

## Servers
- Eclipse Jetty: [jetty/jetty.project#15316](https://github.com/jetty/jetty.project/pull/15316)
- Apache Tomcat: [apache/tomcat#1026](https://github.com/apache/tomcat/pull/1026)

## Caches / CDNs
- Cloudflare workerd — body-keyed QUERY caching (RFC 10008 §2.7): [cloudflare/workerd#6849](https://github.com/cloudflare/workerd/issues/6849)

## Testing / interoperability
- [`rfc10008-interop`](https://github.com/A1darbek/rfc10008-interop) — evidence-first portable checks and machine-readable receipts across independent HTTP QUERY implementations.

## Frameworks
- Spring: [spring-projects/spring-framework#36988](https://github.com/spring-projects/spring-framework/issues/36988)
- Ruby on Rails (forum proposal): [discuss.rubyonrails.org #91255](https://discuss.rubyonrails.org/t/proposal-support-for-the-http-query-method-rfc-10008/91255)

## Adopters
- [Ayder](https://github.com/A1darbek/ayder) — HTTP-native durable event log using QUERY for read-only recovery inspection.
- W3C Linked Web Storage protocol — QUERY for search / type-index: [w3c/lws-protocol#179](https://github.com/w3c/lws-protocol/pull/179)

## Related: digest-based QUERY cache negotiation (proposal)
A sketch for letting a digest-aware cache answer a QUERY without re-uploading the body (RFC 9530 `Content-Digest` + `Expect: 100-continue`). Discussion is on the IETF HTTP WG mailing list (`ietf-http-wg@w3.org`); the initial GitHub issue [httpwg/http-extensions#3469](https://github.com/httpwg/http-extensions/issues/3469) redirected there.

---
Maintained by [@jeswr](https://github.com/jeswr). Status reflects the last update.
