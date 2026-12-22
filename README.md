Coder NotesA pure frontend, zero-backend Markdown notebook built for programmers with vanilla HTML / CSS / JavaScript, ready to deploy directly to GitHub Pages. All notes and language preferences are stored locally in the browser's localStorage.Bilingual UI: Supports English and 繁體中文 (Traditional Chinese) with automatic browser language detection (navigator.language) and persistent switching.FeaturesMulti-Note Management — Left sidebar with create, switch, live search, rename, and delete (with in-page confirmation modals). Each note stores id, title, content, and updatedAt.Dual-Pane Markdown Editor with Live Syntax Highlighting — Resizable split editor and live preview (Edit / Split / Preview). The editor overlays a zero-lag syntax highlighter over the <textarea> to color-code Markdown syntax, fenced code blocks, and custom [[code|explanation]] annotations as you type.Interactive Side-by-Side Code Annotations — Wrap any snippet inside a fenced code block with [[code|explanation]]. The preview renders highlighted code with numbered badges alongside an annotation panel; hovering either side highlights its counterpart.Visual Edit Mode & Properties Table — Toggle Visual Edit and Properties in the Live Preview pane to add, select, reorder, or delete blocks directly from the preview. Clicking any block opens its editable rows in the Properties Table (text format conversion, code language & annotation insertion, HTML templates, a Mermaid node-edge builder, and Chart.js type/title/label/dataset editors) with live bidirectional sync back to Markdown.Sandboxed HTML Live Preview — Render interactive HTML/CSS/JS inside an isolated <iframe sandbox="allow-scripts allow-modals"> without showing raw source code.Mermaid Diagrams & Chart.js Charts — Render flowcharts/sequence diagrams (mermaid) and responsive dark-theme charts (chart) directly from JSON definitions.Import / Export — Export the active note as a .codemd file, bundle selected notes into a .zip archive via JSZip, or import single/multiple .codemd, .md, .txt, and .zip files.Custom Fence Syntax ReferenceFence TagPurposecpp, js, python, etc.Syntax-highlighted code block; supports [[code|explanation]] side-by-side annotationshtml-previewRenders live HTML inside a sandboxed <iframe>mermaidRenders Mermaid flowcharts and sequence diagramschartRenders Chart.js data charts from JSONExamples1. Annotated Code Block```cpp
#include <iostream>
using namespace std;

int main() {
  int a, b;
  [[cin >> a >> b;|Read two integer inputs]]
  [[cout << a + b << endl;|Compute and print their sum]]
  return 0;
}
```
2. HTML Live Preview```html-preview
<div style="font-family: system-ui; padding: 16px; text-align: center;">
  <h3>Hello Coder Notes</h3>
  <button onclick="this.textContent='Clicked!'">Click Me</button>
</div>
```
3. Mermaid Diagram```mermaid
graph TD
  A[Start] --> B{Condition}
  B -->|Yes| C[Run]
  B -->|No| D[End]
```
4. Chart.js JSON Chart```chart
{
  "type": "bar",
  "title": "Monthly Sales",
  "labels": ["Jan", "Feb", "Mar"],
  "datasets": [
    { "label": "2026", "data": [12, 19, 8] }
  ]
}
```
Project Structurecoder-notes/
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
Tech Stack (CDN)No build tools, frameworks, or package installs required. Third-party libraries are loaded via CDN:marked (12.0.2) — Markdown parsinghighlight.js (11.9.0) — Code syntax highlighting (github-dark theme)mermaid (10.9.1) — Diagrams & flowchartsChart.js (4.4.1) — Interactive data chartsJSZip (3.10.1) — Client-side .zip import/exportlocalStorage SchemaData is stored under the key coder_notes_app_v1:{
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
Run Locally & Deploy to GitHub PagesLocalOpen index.html directly in any modern browser, or serve the folder with any static server:python3 -m http.server 8000
GitHub PagesPush the contents of coder-notes/ to a GitHub repository.Open Settings → Pages.Under Build and deployment, select Deploy from a branch, choose your main branch and / (root), then click Save.Visit https://<your-username>.github.io/<repo-name>/.
