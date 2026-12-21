---
'@code.store/arcxp-sdk-ts': minor
---

Update node-html-parser from 7.x to 9.x

This removes the vulnerable domutils 3.x from the dependency tree. The SDK now gets domutils 4.1.2 and css-what 8.1.0 through css-select 7.

The public API does not change. HTMLProcessor and htmlToText output stays the same, except in a few edge cases where the old parser was wrong:

- An unclosed `<p>` inside `<td>` no longer breaks the table structure.
- An empty `href=""` is dropped. Before, it became the broken `href=""""`.
- Empty attributes in `raw_html` are written as `alt` instead of `alt=""`. Both mean the same in HTML.
- The text of `<textarea>` and CDATA blocks is kept as is in `htmlToText`.

Some large HTML documents also parse much faster. In 7.x, parse time grew much faster than input size on some pages. One 4.6 MB page took about 3 minutes with 7.x and about 50 ms with 9.x.
