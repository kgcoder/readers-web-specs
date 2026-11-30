# License Notice

This specification is part of the Reader's Web project and is licensed under 
**Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0)**.

You are free to share, copy, and redistribute this specification in any medium or format, 
provided you give appropriate credit, provide a link to the license, and do **not** 
modify the content. 

For details, see: https://creativecommons.org/licenses/by-nd/4.0/

---

# Embedded CDOC Specification (Draft)

**Status:** Early draft — subject to change
**Document Type:** Embedded CDOC (Embedded Collage Document)


An **Embedded CDOC** allows a CDOC to coexist inside a regular HTML page.
The goal is to serve **both the original HTML page and a CDOC from the same URL**, making content available to both ordinary visitors and CDOC-aware clients.

---

## 1. Overview

* **Purpose:** Embed CDOC content inside a standard HTML page without requiring a separate URL.
* **Behavior:** Ordinary visitors see the HTML page. CDOC-aware software extracts and renders the collage from the embedded JSON data.
* **Use Case:** Works with existing websites without duplicating content or using a separate URL.

---

## 2. Embedding Rules

### 2.1 CDOC JSON Data

A `<script>` tag with `type="application/json"` and `id="cdoc-data"` contains all information needed to construct the CDOC.

Example:

```html
<script type="application/json" id="cdoc-data">
{
  "forced": true,
  "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" width=\"800\" height=\"600\">...</svg>",
  "connections": [ ... ]
}
</script>
```

#### Fields:

* **svg** (required): The collage, as a string containing a single `<svg>…</svg>` element. See section 2.2.
* **connections** (optional): Array of connection objects (see section 2.3).
* **forced** (optional): Boolean. When `true`, CDOC-aware clients should always render the page as a CDOC, including when it is opened directly as the main document. When absent or `false`, the client shows the original HTML page to direct visitors and uses the embedded CDOC only when the page is loaded as a connected document.
* **republishing-policy** (optional): Republishing policy for the document. Allowed values: `"allow"` or `"do-not-republish"`. Corresponds to `<metadata><republishing-policy>` in a standalone CDOC. When absent, republishing is implicitly allowed. See the HDOC specification (section 3.2) for full semantics.

The JSON data has no title field. The title of the CDOC is the HTML page's `document.title` (the `<title>` element in `<head>`). It has the same semantics as `<metadata><title>` in a standalone CDOC (see CDOC specification, section 1.0): it identifies the document in browser UI and is never rendered as part of the collage. If the page has no title, clients SHOULD fall back to the page URL.

---

### 2.2 The `svg` Field

The value of `svg` is the same `<svg>` element that a standalone CDOC contains, serialized as a JSON string. All rules of the CDOC specification (section 3) apply to it:

* It must be well-formed XML with `<svg>` as the root element.
* It must have numeric `width` and `height` attributes.
* It is restricted to the static SVG subset defined by the CDOC specification; compliant clients MUST remove disallowed elements and attributes before rendering.

Because the JSON is placed inside a `<script>` element, the sequence `</` MUST be escaped as `<\/` (a valid JSON escape) so that the HTML parser does not end the `<script>` element early. For example, `</svg>` is written as `<\/svg>`.

---

### 2.3 Connections JSON Structure

Embedded CDOC connections use the same JSON structure as Embedded HDOC connections (see Embedded HDOC specification, section 2.4). Floating link ends in a CDOC are typically point ends:

```json
"connections": [
  {
    "url": "https://example.com/page",
    "title": "Page Title",
    "flinks": [
      "p|x:42.5;y:118.3;r:0.147_i:769;l:256;h:ff3d6e;e:Vy4="
    ]
  }
]
```

---

### 2.4 Equivalent Standalone CDOC

The data above maps to a standalone CDOC as follows:

| Embedded CDOC | Standalone CDOC |
|---------------|-----------------|
| `document.title` of the HTML page | `<metadata><title>` |
| `republishing-policy` | `<metadata><republishing-policy>` |
| `svg` | `<svg>` |
| `connections` | `<connections>` (each object becomes a `<doc url="…" title="…">` element whose text content is its `flinks`, one per line) |

The example from section 2.1, on a page whose `<head>` contains `<title>My Collage</title>`, is equivalent to:

```xml
<cdoc>

<metadata>
<title>My Collage</title>
</metadata>

<svg xmlns="http://www.w3.org/2000/svg" width="800" height="600">...</svg>

<connections>
  <doc url="https://example.com/page" title="Page Title">
p|x:42.5;y:118.3;r:0.147_i:769;l:256;h:ff3d6e;e:Vy4=
  </doc>
</connections>

</cdoc>
```

---

## 3. Client Detection

A client detects an Embedded CDOC by locating a `<script type="application/json" id="cdoc-data">` element in the HTML page and parsing its text content as JSON.

Detection order when parsing an HTML page:

1. Check for Embedded HDOC (`id="hdoc-data"`).
2. If not found, check for Embedded CDOC (`id="cdoc-data"`).
3. If not found, check for Embedded CONDOC (`id="condoc-data"`).

---

## 4. Notes

* If the `svg` field is missing or is not a valid `<svg>` element, the client must reject the document.
* Unknown fields must be ignored.
* This format is **still a draft**; fields may be added in the future.
* The Embedded CDOC format allows a website to **maintain a single URL** while making a collage available to both HTML and CDOC-aware software.
