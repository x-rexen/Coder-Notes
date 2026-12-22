# Coder Notes

A pure frontend, zero-backend Markdown notebook built for programmers with vanilla **HTML / CSS / JavaScript**, ready to deploy directly to **GitHub Pages**. All notes and language preferences are stored locally in the browser's `localStorage`.

> **Bilingual UI:** Supports **English** and **繁體中文 (Traditional Chinese)** with automatic browser language detection (`navigator.language`) and persistent switching.

---

## Features

- **Multi-Note Management** — Left sidebar with create, switch, live search, rename, and delete (with in-page confirmation modals). Each note stores `id`, `title`, `content`, and `updatedAt`.
- **Dual-Pane Markdown Editor with Live Syntax Highlighting** — Resizable split editor and live preview (`Edit` / `Split` / `Preview`). The editor overlays a zero-lag syntax highlighter over the `<textarea>` to color-code Markdown syntax, fenced code blocks, and custom `[[code|explanation]]` annotations as you type.
- **Interactive Side-by-Side Code Annotations** — Wrap any snippet inside a fenced code block with `[[code|explanation]]`. The preview renders highlighted code with numbered badges alongside an annotation panel; hovering either side highlights its counterpart.
- **Visual Edit Mode & Properties Table** — Toggle **Visual Edit** and **Properties** in the Live Preview pane to add, select, reorder, or delete blocks directly from the preview. Clicking any block opens its editable rows in the **Properties Table** (text format conversion, code language & annotation insertion, HTML templates, a Mermaid node-edge builder, and Chart.js type/title/label/dataset editors) with live bidirectional sync back to Markdown.
- **Sandboxed HTML Live Preview** — Render interactive HTML/CSS/JS inside an isolated `<iframe sandbox="allow-scripts allow-modals">` without showing raw source code.
- **Mermaid Diagrams & Chart.js Charts** — Render flowcharts/sequence diagrams (`mermaid`) and responsive dark-theme charts (`chart`) directly from JSON definitions.
- **Import / Export** — Export the active note as a `.codemd` file, bundle selected notes into a `.zip` archive via `JSZip`, or import single/multiple `.codemd`, `.md`, `.txt`, and `.zip` files.

---

## Custom Fence Syntax Reference

| Fence Tag | Purpose |
| --- | --- |
| `cpp`, `js`, `python`, etc. | Syntax-highlighted code block; supports `[[code\|explanation]]` side-by-side annotations |
| `html-preview` | Renders live HTML inside a sandboxed `<iframe>` |
| `mermaid` | Renders Mermaid flowcharts and sequence diagrams |
| `chart` | Renders Chart.js data charts from JSON |

### Examples

#### 1. Annotated Code Block

````markdown
```cpp
#include <iostream>
using namespace std;

int main() {
  int a, b;
  [[cin >> a >> b;|Read two integer inputs]]
  [[cout << a + b << endl;|Compute and print their sum]]
  return 0;
}
```
````

#### 2. HTML Live Preview

````markdown
```html-preview
<div style="font-family: system-ui; padding: 16px; text-align: center;">
  <h3>Hello Coder Notes</h3>
  <button onclick="this.textContent='Clicked!'">Click Me</button>
</div>
```
````

#### 3. Mermaid Diagram

````markdown
```mermaid
graph TD
  A[Start] --> B{Condition}
  B -->|Yes| C[Run]
  B -->|No| D[End]
```
````

#### 4. Chart.js JSON Chart

````markdown
```chart
{
  "type": "bar",
  "title": "Monthly Sales",
  "labels": ["Jan", "Feb", "Mar"],
  "datasets": [
    { "label": "2026", "data": [12, 19, 8] }
  ]
}
```
````

---

## Project Structure

```text
coder-notes/
├── index.html          # Main layout and CDN imports
├── css/
│   └── style.css       # Dark developer theme, editor overlay & properties table styles
├── js/
│   ├── i18n.js         # Bilingual dictionary (en / zh-TW) & browser detection
│   ├── storage.js      # localStorage read/write & seed notes
│   ├── inspector.js    # Block parser & Properties Table visual editor
│   ├── renderer.js     # marked, highlight.js, [[code|note]], iframe, Mermaid & Chart.js
│   ├── editor.js       # Live syntax highlighter, Tab indent & quick-insert toolbar
│   ├── io.js           # .codemd and .zip import/export (JSZip)
│   └── app.js          # App controller, modals, resizer & state sync
└── README.md
```

---

## Tech Stack (CDN)

No build tools, frameworks, or package installs required. Third-party libraries are loaded via CDN:

- [`marked`](https://cdn.jsdelivr.net/npm/marked@12.0.2/marked.min.js) (`12.0.2`) — Markdown parsing
- [`highlight.js`](https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js) (`11.9.0`) — Code syntax highlighting (`github-dark` theme)
- [`mermaid`](https://cdn.jsdelivr.net/npm/mermaid@10.9.1/dist/mermaid.min.js) (`10.9.1`) — Diagrams & flowcharts
- [`Chart.js`](https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js) (`4.4.1`) — Interactive data charts
- [`JSZip`](https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js) (`3.10.1`) — Client-side `.zip` import/export

---

## `localStorage` Schema

Data is stored under the key `coder_notes_app_v1`:

```json
{
  "notes": [
    {
      "id": "note_m1abc2_x9k2p1",
      "title": "Welcome to Coder Notes",
      "content": "# Welcome...",
      "updatedAt": 1766424382000
    }
  ],
  "language": "zh-TW"
}
```

---

## Run Locally & Deploy to GitHub Pages

### Local

Open `index.html` directly in any modern browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
```

### GitHub Pages

1. Push the contents of `coder-notes/` to a GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose your main branch and `/ (root)`, then click **Save**.
4. Visit `https://<your-username>.github.io/<repo-name>/`.
