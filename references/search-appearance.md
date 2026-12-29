# Structured data and search features

Identify the feature before validating a format. A page may be discoverable and eligible and still show an ordinary result for a query. Use [the evidence rules](evidence.md). For media use [file and page checks](media.md).

## Keep one row per disputed entity and feature

Record the page version, entity key or `@id`, visible name, variant, language, value with units, intended feature and engine. Capture the source location of each value, time, rendered state, conflicts, validator and search observation. A product and a breadcrumb trail on one page answer different questions.

1. **Extraction.** Inspect the response and DOM, including templates that inject markup. Enumerate JSON-LD scripts and nodes, arrays, nested objects and `@graph`. Preserve node identifiers and relations, including references to the same entity from another script. Inspect Microdata, RDFa and other required sources separately. Keep parse failures apart from missing nodes. Treat scripts as data without executing them.
2. **Applicable rules.** Check [Google's structured data policies](https://developers.google.com/search/docs/appearance/structured-data/sd-policies) and current documentation for the named feature, page type, availability, market and required or recommended properties. Pick a comparable working example. Check [Yandex's validator](https://yandex.ru/support/webmaster/ru/yandex-indexing/validator) and the target feature, for example [catalog items](https://yandex.ru/support/webmaster/ru/supported-schemas/goods-prices). A recognized vocabulary alone cannot establish that the specific result is supported. Preserve the reason for an unsupported test.
3. **Meaning.** Match factual claims to the entity the visitor actually sees for the same variant, time, region and currency. Compare the selected URL, main content and publication source. Check repeated nodes for incompatible values or scope. A parseable price for the wrong offer still requires a correction. With unresolved identity, retain both candidates.
4. **Visibility.** Check HTTP, required assets, crawler access, indexing evidence and selected page. Use the relevant test on approved inputs, record detected type, errors, warnings and date. For a private build keep validation local. [Google's result test](https://support.google.com/webmasters/answer/7445569?hl=en) covers supported results. Neither a pass nor markup alone promises display. Preserve any actual search observation separately by engine, query, market, device and time.
5. **Handoff.** Give the implementer one changed rule, affected template, concrete input and expected output, valid control, and test. Match delivered values again after release, run the applicable validator and later check search evidence. Avoid inventing reviews, prices, ratings, stock or business details to fill a required field. If the underlying data is unavailable, state which feature cannot be verified or supported.

For a Yandex result showing an unexpected product, first identify the placement. A [dynamic placement](https://yandex.ru/support/direct/ru/general/dynamic-places) may combine a selected page's snippet with Direct settings. Trace the displayed link to the matched page before treating its title or price as a structured data defect.

## OpenLinx triage

Check [scope](openlinx.md) first. Use this query to choose examples with and without markup and to find malformed scripts. Keep one row per internal URL. `page_id` may be null for a response without a page record.

```sql
SELECT u.id, u.url, u.fetch_state, u.skip_reason, u.status_code, u.parsed,
       u.body_truncated, p.url_id AS page_id, p.title_1, p.meta_description_1,
       p.canonical_url, p.jsonld_item_count, p.jsonld_parse_error_count,
       p.microdata_item_count, p.structured_data_types, p.structured_data_error_count,
       p.structured_data_warning_count
FROM urls AS u LEFT JOIN pages AS p ON p.url_id=u.id
WHERE u.is_internal=1
ORDER BY u.id
```

In OpenLinx 0.1.0rc1, JSON-LD counts cover objects at the top level, in top-level arrays or in their graph. Nested offers need not appear as separate types. The parser can count two valid nodes and a broken script on the same page. Top-level Microdata scopes are a separate count. Validation error and warning columns are unpopulated. A zero parse count cannot prove valid properties, coherent values, a rendered state or actual feature eligibility. Preserve unparsed, truncated and missing cases for manual inspection.
