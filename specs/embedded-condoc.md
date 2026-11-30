# License Notice

This specification is part of the Reader's Web project and is licensed under 
**Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0)**.

You are free to share, copy, and redistribute this specification in any medium or format, 
provided you give appropriate credit, provide a link to the license, and do **not** 
modify the content. 

For details, see: https://creativecommons.org/licenses/by-nd/4.0/

---

# Embedded CONDOC Specification (Draft)

**Status:** Early draft — subject to change
**Document Type:** Embedded CONDOC (Embedded Connection Document)


An **Embedded CONDOC** allows a CONDOC to coexist inside a regular HTML page.
The goal is to serve **both the original HTML page and a CONDOC from the same URL**, making content available to both ordinary visitors and CONDOC-aware clients.

---

## 1. Overview

* **Purpose:** Embed CONDOC content inside a standard HTML page without requiring a separate URL.
* **Behavior:** Ordinary visitors see the HTML page. CONDOC-aware software extracts the connection document from the embedded JSON data.
* **Use Case:** Allows any page to annotate a third-party URL with connections without creating a separate `.condoc` file.

---

## 2. Embedding Rules

### 2.1 CONDOC JSON Data

A `<script>` tag with `type="application/json"` and `id="condoc-data"` contains all information needed to construct the CONDOC.

Example:

```html
<script type="application/json" id="condoc-data">
{
  "description": "Optional description of this connection document.",
  "forced": true,
  "main": "https://example.com/some-article",
  "connections": [ ... ]
}
</script>
```

#### Fields:

* **description** (optional): Plain-text description. Corresponds to `<description>` in a standalone CONDOC.
* **main** (required): URL of the external document to load as the main (left-panel) document. Corresponds to `<main>` in a standalone CONDOC, and follows the same rules, including parsing rules for HTML documents (see CONDOC specification, section 2.4).
* **connections** (optional): Array of connection objects linking anchors in the main document to pages on the right (see section 2.2).
* **forced** (optional): Boolean. When `true`, CONDOC-aware clients should always render the page as a CONDOC when it is opened directly. When absent or `false`, the client shows the original HTML page and renders the embedded CONDOC only on an explicit user request. A CONDOC (standalone or embedded) is never loaded as a connected document, so the flag has no other effect.

The JSON data has no title field. The title of the CONDOC is the HTML page's `document.title` (the `<title>` element in `<head>`). It has the same semantics as `<title>` in a standalone CONDOC, including the rules for choosing the tab/window title (see CONDOC specification, section 2.1).

---

### 2.2 Connections JSON Structure

Embedded CONDOC connections use the same JSON structure as Embedded HDOC connections (see Embedded HDOC specification, section 2.4). The first end of each floating link refers to the `main` document:

```json
"connections": [
  {
    "url": "https://example.com/related-page",
    "title": "Related Page",
    "flinks": [
      "i:12;l:44;h:ff3d6e;e:Vy4=_p|x:42.5;y:118.3;r:0.147"
    ]
  }
]
```

---

### 2.3 Equivalent Standalone CONDOC

The data above maps to a standalone CONDOC as follows:

| Embedded CONDOC | Standalone CONDOC |
|-----------------|-------------------|
| `document.title` of the HTML page | `<title>` |
| `description` | `<description>` |
| `main` | `<main>` |
| `connections` | `<connections>` (each object becomes a `<doc url="…" title="…">` element whose text content is its `flinks`, one per line) |

The example from section 2.1, on a page whose `<head>` contains `<title>My Connections</title>`, is equivalent to:

```xml
<condoc>

<title>My Connections</title>

<description>Optional description of this connection document.</description>

<main>https://example.com/some-article</main>

<connections>
  <doc url="https://example.com/related-page" title="Related Page">
i:12;l:44;h:ff3d6e;e:Vy4=_p|x:42.5;y:118.3;r:0.147
  </doc>
</connections>

</condoc>
```

---

## 3. Client Detection

A client detects an Embedded CONDOC by locating a `<script type="application/json" id="condoc-data">` element in the HTML page and parsing its text content as JSON.

Detection order when parsing an HTML page:

1. Check for Embedded HDOC (`id="hdoc-data"`).
2. If not found, check for Embedded CDOC (`id="cdoc-data"`).
3. If not found, check for Embedded CONDOC (`id="condoc-data"`).

---

## 4. Notes

* The `main` field is required; if absent or empty, the client will reject the document.
* Unknown fields must be ignored.
* This format is **still a draft**; fields may be added in the future.
* The Embedded CONDOC format allows a website to **maintain a single URL** while making connection annotations available to both HTML and CONDOC-aware software.
