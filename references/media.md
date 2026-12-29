# Images and video in search

Use [the scope checks](openlinx.md) with a crawl and [the evidence rules](evidence.md) when recommending changes. Keep the page, placement, candidate files and observed file distinct. A URL may serve different content across width, pixel ratio, device, date and region.

## Images

1. For a representative placement capture page URL, element and role, surrounding text, `img src`, `picture/source`, `srcset`, sizes and media conditions. At each relevant viewport record the selected `currentSrc`, image request and response, decoded dimensions and visible result. Check useful fallbacks, loading without a required action, blocked resources, errors, wrong content behind a 200, expiring links and CDN transformations.
2. Apply the [W3C alternative text decision tree](https://www.w3.org/WAI/tutorials/images/decision-tree/). Give an informative image a useful equivalent. If a link or button has only an image, describe the purpose or destination and check the accessible name. Keep intentional empty alternatives for decorative or redundant images. Distinguish missing, explicitly empty, whitespace and text in the original markup. Presence alone cannot show relevance.
3. For [Google Images](https://developers.google.com/search/docs/appearance/google-images) check a discoverable HTML image with a real fallback in `img src`. A CSS background alone is unsuitable for an image intended for indexing. For [Yandex](https://yandex.ru/support/webmaster/ru/recommendations/using-graphics) check the useful alternative and textual navigation, especially for image menus. Check access to both page and files per relevant robot. Record the observed search result separately.
4. Retest a broken narrow candidate alongside a working wide one, with and without a warm cache if transformations differ. Verify both the HTTP status and the meaning of the file. Keep decorative and linked-image controls.

```sql
SELECT l.source_url_id AS source_id, s.url AS page, l.ordinal,
       l.element, l.attribute, l.alt_text, l.target_url_id AS target_id,
       t.url AS file_url, t.in_scope, t.fetch_state, t.skip_reason, t.status_code,
       t.content_type, t.redirect_url_id
FROM links AS l JOIN urls AS s ON s.id=l.source_url_id
LEFT JOIN urls AS t ON t.id=l.target_url_id
WHERE l.type='image' AND s.is_internal=1
ORDER BY l.source_url_id, l.ordinal
```

In OpenLinx 0.1.0rc1 each row represents a discovered reference. The same `img` can produce several rows. On `img`, null may signal a missing attribute or failed extraction. Empty text can result from normalization. A `source` row has no image alternative of its own. Do not count it as an `img` defect. Preserve placement keys, count distinct targets separately and inspect the original element before estimating changes. The crawler cannot tell which file a visitor selected. Missing lazy placeholders may produce no row at all.

## Video

For [Google video results](https://developers.google.com/search/docs/appearance/video), distinguish a dedicated page whose main purpose is watching this video from a product page with supporting footage. Check the indexed watch page, a prominent available player, stable and fetchable thumbnail, supported file, access to the stream where required, and agreement among visible content, poster and video metadata. Record any reported indexing reason separately. A page may be indexed while its video is absent.

For [Yandex video](https://yandex.ru/support/webmaster/ru/search-appearance/video), distinguish finding a public video from displaying an embedded player from this site. Check the specific player conditions and permissions for external embeds. The same video may be grouped across sources. Avoid promising that one host will appear. A thumbnail request alone proves neither playback nor selection.

Retest a direct visit on mobile and desktop, playback on an authorized fixture, and a known working video. For a signed resource record expiration without sharing the token. Do not expose a private stream to improve discovery.
