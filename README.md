# VaryQuay 1.0

[配布ZIPをダウンロード](./VaryQuay-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline HTTP Vary-only matching review

A report endpoint serves different language/encoding variants at the same URI. Comparing only the URI may group inappropriate candidates. The default response might omit Vary, a request's empty Accept-Encoding may be mistaken for an absent field, or repeated header lines may be represented differently in a saved trace.

VaryQuay compares explicit, non-personal saved HTTP/1.1 captures using a strict lexical preflight and native HTTP parsing. For each query it shows the same-resource candidate set, which stored responses match its conservative Vary model, which do not match, which cannot be normalized, and whether the matching response bodies have distinct byte hashes. It never runs a cache, makes a network request, recommends reuse, or changes server configuration.

## Run

Python 3.10+ (standard library only). No network, account, paid API or package installation. Use non-personal, trusted, saved captures; never include credentials, cookies or real confidential payloads.

    python vary_quay.py examples/captures.json > review.json

Manifest contains variants (original request, response headers, exact saved body) and queries (request to compare) with explicit scheme:

    {
      "variants":[
        {"id":"old","scheme":"https","request":"old-request.http",
         "response":"old-response.http","body":"old-body.txt"}
      ],
      "queries":[
        {"id":"next","scheme":"https","request":"next-request.http"}
      ]
    }

All file references are relative to the manifest folder, no parent traversal or external symlink. Each HTTP header file has a start line, CRLF-delimited ASCII fields, and a final CRLF empty line. Do not include body bytes in the header file. The body file contains the exact captured representation byte stream and is hashed locally (not decoded or displayed). Example request (save with CRLF):

    GET /dispatch HTTP/1.1
    Host: reports.example.invalid
    Accept-Language: en-US, en;q=0.8

Example response: HTTP/1.1 200 OK, Content-Length: 13, Vary: Accept-Language and final blank line, with a separate 13-byte body file. Content-Length, if present, must match the exact supplied bytes. The native HTTPResponse reader actually consumes the complete saved response in memory to confirm headers/body. All HTTP request fields are also checked against native http.client.parse_headers.

Output JSON includes IDs, input/header/body SHA-256 hashes, body lengths, Vary field names, query matching results and statistics, not the actual URI, header values, raw bodies or local paths. Hashes can still be sensitive; keep reports local. The source captures are not modified. Exit 0 means review computed, even with unresolved/mismatching candidates; exit 1 means malformed, unsupported or unavailable input.

## Matching scope

Resource key is GET + explicit scheme + lowercased Host + exact literal origin-form path/query. No default-port, percent-encoding or other URI equivalence. Different key is out of scope for matching; scheme/host/target identity is represented in the report by a SHA-256 digest.

Vary field names are case-insensitive; multiple Vary lines and repeated names combined in order then deduplicated for field selection. An absent Vary or present empty list nominates no fields. A standalone wildcard always fails matching. Malformed wildcard mixed with names is refused.

For every nominated request field:
- absent from both matches; absent from just one cannot match, even if the present field is empty.
- Accept-Encoding: ordered coding tokens, optional q weights. Coding tokens and weight names case-insensitive; q defaults to 1 and allows HTTP qvalue syntax (0–1, up to three fractional digits, exact integer thousandths). Comma members across occurrences combine in original order; bounded empty list elements are ignored. No reordering, wildcard expansion, duplicate collapsing, negotiation or alias equivalence.
- Accept-Language: same order/weight operations for RFC 4647 basic language ranges and wildcard. No preference reordering or language matching/negotiation.
- Host: lowercased exact syntax. Other field values: exact ordered vector of trimmed occurrences; no generic comma splitting, case folding or extension-specific normalization.
- Unsupported grammar for the two preference fields remains unresolved when present on both sides. A presence mismatch settles that pair as not matching; otherwise unresolved grammar is reported even if other fields differ.

This is an intentionally narrower comparison than all equivalences permitted by RFC 9111. different_under_model is a model discrepancy, not proof that every standards-compliant cache must reject the pair. A known equivalent normalization or a configured cache policy outside this subset could differ. Vary-only match is a necessary kind of check, not ordinary cacheability/freshness/revalidation/authorization confirmation.

For each query:
- same_resource_variants: the URI-only comparison baseline.
- matching_variants, excluded_under_model, unresolved_variants and exact field-level reasons.
- ambiguous_payloads: more than one distinct byte body hash among matches; one_payload_among_matches: exactly one distinct body hash (possibly several responses). Body equality is not full representation/metadata equivalence.
- no_match_under_model: none matched, none unresolved; unresolved_semantics: some potential match could not be normalized. No freshness-based winner, most-recent selection or reuse decision.

Cache-Control presence is recorded but **not interpreted**; no-store/private/no-cache, age, validators, stale responses, incomplete response semantics and actual RFC cache behavior are outside scope. A matching body is never declared safe to serve. Do not use this audit as access control or to modify a live cache.

## Synthetic example

Eight variants, nine queries. The default response has no Vary while specific variants nominate language/encoding/custom field. English case/weight spelling and split lines normalize consistently; reversed list order remains different under model. Present-empty encoding and absent encoding select different variants. Unknown q syntax is unresolved. Custom repeated fields and one comma-literal line are kept distinct. Standalone wildcard never matches.

64 same-resource pairs, 17 model matches, 46 excluded, 1 unresolved; 7 ambiguous queries, 1 no-match (different resource) and 1 unresolved. Actual native HTTP request parser and HTTPResponse body parser independently replay 17 requests / 8 responses without sockets or network. These are synthetic diagnostic captures, not a deployed service.

## Boundaries and privacy

ASCII HTTP/1.1 GET origin-form request and 200 response only; explicit HTTP/HTTPS scheme, single simple ASCII Host (domain/IPv4 with optional numeric port; no IPv6), literal path/query, no fragment/backslash, simple valid percent escapes. Bodyless request. No HTTP/2/3, status 304/redirect/range/conditional requests, transfer encoding/trailers/upgrade, obs-fold, non-ASCII field values, ambiguous Content-Length or Connection-nominated custom fields. Headers ≤16 KiB, max 96 fields, 8192 bytes/line; body ≤1 MiB; ≤64 variants and ≤64 queries; manifest ≤64 KiB; total unique capture bytes ≤16 MiB. Paths limited to manifest folder. Trusted copies only.

Reject known sensitive headers (e.g. Authorization, Cookie, Set-Cookie, proxy/authentication, X-API-Key, token/forwarding headers); not a general secret detector or redactor. Use synthetic/non-personal sanitized captures. Raw bodies and headers are never fetched, rendered or sent. No actual cache engine/live origin, real service traffic, other OS or HTTP library conformance validated. The native test is the actual standard-library message parser, not a production cache simulation.

## Primary sources / comparison

[RFC 9111 §4.1](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.1) specifies matching nominated request fields, allowed normalizations, absent-field rule and wildcard failure; it also addresses ambiguity/freshness separately. [RFC 9110 §5 and §12](https://www.rfc-editor.org/rfc/rfc9110.html) provide field-line combination, qvalues, Accept-Encoding, Accept-Language and Vary; [RFC 4647 §2.1](https://www.rfc-editor.org/rfc/rfc4647.html#section-2.1) gives basic language ranges. This tool uses a bounded normalization subset and an explicit per-capture candidate report rather than a cache implementation.

Existing DigestBerth checks Content-Digest/Repr-Digest and strong ETag range merge; DownloadNameReceipt concerns Content-Disposition filename interpretation; RouteWitness concerns static URL-to-final status/asset mapping. VaryQuay instead audits representation selection metadata across saved requests and responses. Masanori-Spec repository search HTTP Vary cache variant and saved artifact title VaryQuay/VaryReceipt returned no matches (limited inventory, not proof of novelty or demand).

## Verification

    python tests/oracle.py
    python tests/guards.py

Two installed Python runtimes (3.12.16 and 3.13.5) each reproduced 144 generated batches, 1121 variants, 1060 queries; 2181 actual HTTP request parses, 1465 native response/body checks; 4672 same-resource pairs, 6010 field comparisons, 1810 matches, 2413 not matched and 449 unresolved, plus 3644 different-resource pairs; 259 ambiguous, 229 one-byte-payload, 246 no-match and 326 unresolved queries. Independent known semantic field values, native parsing, full expected per-query candidates and identical source capture manifests, 144 repeated identical reports and 88 guard/control CLI invocations per runtime. See verification/. The fixture generator tests the actual command entry point and native parser controls; use a fresh copy without existing examples (move the included examples folder aside first).
