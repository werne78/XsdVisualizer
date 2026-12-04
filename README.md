# XSD Visualizer & XML Instance Studio

**100% Offline Single-File HTML5 Application** for visualizing multi-file XML Schema (`*.xsd`) hierarchies, exploring cross-file dependencies, attributes, facets, and documentation, as well as interactively creating, importing, visualizing, and validating custom XML instances directly in the browser.

> **Bilingual UI (DE / EN):** Switch seamlessly between **Deutsch** and **English** at any time via the `🌐 EN` / `🌐 DE` button in the top-right header (preference persisted locally).
>
> **Zero Dependencies & Air-Gapped Ready:** Everything lives in a single [`index.html`](index.html) file using native browser APIs (`DOMParser`, `XMLSerializer`, `FileReader`, inline `<svg>`, CSS Grid, Vanilla ES2022 JS). No web server, no CDN, no internet connection required — ideal for confidential or air-gapped enterprise schemas.

---

## ✨ Key Features / Funktionsumfang

| Area | Capabilities |
| :--- | :--- |
| **Multi-XSD & Folder Loader** | Drag & drop or pick multiple `.xsd` files **or an entire folder including all subfolders** (`📁 Load Folder` via `webkitdirectory` or recursive folder Drag & Drop via `webkitGetAsEntry`). Automatically skips unrelated files (`.pdf`, `.md`, images, `.git`, `node_modules`). Resolves `<xs:import>`, `<xs:include>` (including Chameleon includes), namespaces, prefixes (`xs:`, `xsd:`, default NS), inheritance (`extension`/`restriction`), `group`, `attributeGroup`, and anonymous inline types entirely in memory. |
| **Object Explorer & History** | Instant full-text search across names & `<xs:documentation>`, filter by `targetNamespace` and object category (`Elements`, `ComplexTypes`, `SimpleTypes`, `Groups`), plus browser-style Back/Forward navigation (`Alt+←` / `Alt+→`) and clickable breadcrumbs. |
| **3-Tab Detail Inspector** | **1. Documentation:** Metadata, cardinality, type/base links, formatted `<xs:documentation>` (with automatic type-doc fallback) & `<xs:appinfo>`. **2. Attributes & Facets:** Effective own + inherited attributes (`required`/`optional`, `default`/`fixed`) and full facet/enumeration tables with per-value descriptions. **3. Dependencies:** Base type chain, derived subtypes, inbound *"Where Used?"* (`usedBy`), and outbound references (`uses`). |
| **View 1: XSD Structure Tree** | Horizontal XMLSpy-style SVG tree with pan & zoom, compositor badges (`sequence` `•••`, `choice` `⑂`, `all` `≡`), solid vs. dashed optional borders, `@N` attribute counters, cardinality pills (`0..1`, `1..*`), cycle protection (`↻`), interactive `[+]`/`[−]` branch folding, and `.svg` export. |
| **View 2: Type Dependency Graph (UML)** | Layered UML-style graph with a detailed center compartment box (`«stereotype»`, attributes, child elements/facets), hollow inheritance arrows (`extends` / `restricts`), reference arrows, toggleable neighborhood depth (`1 Hop` / `2 Hops`), and click-to-recenter navigation. |
| **XML Instance Builder & Validator** | Pick any global root element (or ComplexType) to generate either a required skeleton or a complete W3C-valid sample XML (with automatic concrete `xsi:type` selection for abstract base types and pattern/enum synthesis). Interactively toggle optional attributes, switch `<xs:choice>` branches, add/clone/reorder repeating elements (`0..*`), edit values with enum dropdowns, and view live **formatted XML** (with optional XSD doc comments) alongside a **graphical XML Instance SVG Tree**. |
| **Existing XML Import & Live Check** | Drop or paste existing `.xml` files to hydrate them into the interactive builder while preserving unknown elements/attributes. Live rule-based XSD validation checks required/fixed attributes, `minOccurs`/`maxOccurs`, `sequence` order, `choice` exclusivity, primitive datatypes, enumerations, anchored regex patterns, lengths, and numeric ranges — clicking any issue jumps directly to the affected node. |

---

## 🚀 Quick Start / Schnellstart

1. **Open the app:** Double-click [`index.html`](index.html) to open it directly in any modern browser (Chrome, Edge, Firefox). No installation or local server is needed.
2. **Try the built-in Demo:** Click **`✨ Load Demo XSDs`** / **`✨ Demo-XSDs laden`** in the top toolbar to explore a 3-file cross-namespace schema (`common.xsd`, `party.xsd`, `order.xsd`).
3. **Or drag & drop your own schemas or folders:**
   - Drop multiple `.xsd` files **or an entire root folder (with nested subfolders)** anywhere onto the browser window, or click **`📁 Load Folder`** / **`📁 Ordner laden`**. Non-XSD files inside the folder tree are automatically ignored.
   - If an `<xs:import>` or `<xs:include>` references a file you haven't loaded yet, the yellow warning banner tells you exactly which file/namespace is missing so you can drop or load it right away.
4. **Build or import XML:**
   - Switch to **`🧩 XML Instance Builder`** (or click **`⚡ Build as XML`** from any diagram/inspector).
   - Click **`✨ Generate Sample XML`** for a ready-to-use valid instance, or **`📥 Import XML`** and test with [`samples/valid-order.xml`](samples/valid-order.xml) and [`samples/invalid-order.xml`](samples/invalid-order.xml).

---

## 🧭 User Guide & Shortcuts

### Keyboard Shortcuts
| Shortcut | Action |
| :--- | :--- |
| `/` | Focus Object Explorer search input |
| `Alt + ←` | Navigate back in object history |
| `Alt + →` | Navigate forward in object history |
| `Esc` | Close open modals (`Files & Imports`, `XML Import`) |

### Diagram Controls
- **Pan:** Drag background with left mouse button.
- **Zoom:** Mouse wheel (zooms around cursor) or `+` / `-` / `⊡ Fit View` buttons.
- **Structure Tree interaction:** Single-click a node to inspect its details, attributes, and documentation in the right panel; double-click to focus that node as the new tree root; click `[+]` / `[−]` to expand/collapse branches.
- **UML Graph interaction:** Click any neighbor box to smoothly re-center the dependency graph on that object.

### Themes & Language
- **Dark / Light Mode:** Click `🌗 Theme` in the top-right header.
- **Deutsch / English:** Click `🌐 EN` / `🌐 DE` in the top-right header.

---

## ⚙️ Supported XSD Scope & Known Limitations

**Supported (covers ~95% of real-world XSD 1.0 schemas):**
- Prefix-agnostic XML Schema parsing (`xs:`, `xsd:`, default namespace)
- Multi-file `<xs:import>`, `<xs:include>`, and Chameleon includes
- Global & local `<xs:element>` (`ref`, `type`, anonymous inline types, `minOccurs`, `maxOccurs`, `default`, `fixed`, `nillable`, `abstract`)
- `<xs:complexType>` (`sequence`, `choice`, `all`, `complexContent` / `simpleContent` with `extension` & `restriction`, `mixed`, `abstract`)
- Polymorphism via `xsi:type` on derived `complexType` hierarchies
- `<xs:simpleType>` (`restriction`, `list`, `union`) with facets (`enumeration` + per-enum documentation, `pattern`, `minLength`, `maxLength`, `length`, `minInclusive`, `maxInclusive`, `minExclusive`, `maxExclusive`, `totalDigits`, `fractionDigits`)
- `<xs:group>`, `<xs:attributeGroup>`, global & local `<xs:attribute>`, `<xs:any>`, `<xs:anyAttribute>`
- `<xs:annotation>` (`<xs:documentation>` with `xml:lang` and `<xs:appinfo>`)

**Intentional Browser/Offline Boundaries:**
- External HTTP/HTTPS `schemaLocation` URLs are not fetched automatically (offline-first & CORS-safe); drop referenced files locally instead.
- XSD 1.1 `<xs:assert>` (XPath 2.0) and `<xs:redefine>`/`<xs:override>` are not evaluated.

---

## 📂 Repository Structure

```text
XsdVisualizer/
├── index.html                              # Complete standalone offline single-file HTML5 app (DE/EN)
├── README.md                               # Application documentation (this file)
├── samples/                                # Non-confidential multi-XSD & XML test files
│   ├── common.xsd                          # Base types, enums with docs, patterns, attributeGroup (xsd: prefix)
│   ├── party.xsd                           # Abstract base type, extension subtypes, recursive ParentCompany
│   ├── order.xsd                           # Cross-namespace imports, simpleContent, anonymous type, xs:choice
│   ├── valid-order.xml                     # Valid multi-namespace XML instance (0 validation errors)
│   └── invalid-order.xml                   # Deliberately invalid XML (tests 10 distinct validator rules)
├── 00_ARCHITEKTUR_UND_SPEZIFIKATION.md     # Full technical architecture & window.XsdApp contract (DE)
├── 01_GEMMA4_BUILD_PROMPTS.md              # 10-phase copy-paste build playbook for local gemma4:31b (DE)
└── 02_TEST_SCHEMAS_UND_XML_BEISPIELE.md    # Acceptance test guide & embedded reference schemas (DE)
```

### Internal Single-File Architecture (`index.html`)
Internally, `index.html` is cleanly organized into 10 isolated `<script id="slot-...">` modules communicating exclusively through `window.XsdApp`:
- `#slot-0-init` — Global state, Event Bus, and DE/EN i18n dictionary (`XsdApp.i18n`)
- `#slot-1-core` — QName/XML utilities, multi-file & recursive folder loader, and built-in 3-file demo
- `#slot-2-parser` — Prefix-agnostic XSD DOM parser
- `#slot-3-resolver` — Cross-file merger, cycle-safe inheritance/group resolver & bidirectional dependency index
- `#slot-4-inspector` — Object Explorer, history breadcrumbs & 3-tab Detail Inspector
- `#slot-5-tree-view` — Reusable SVG Pan/Zoom/Export controller & horizontal XSD Structure Tree
- `#slot-6-uml-view` — Layered UML Type Dependency Graph
- `#slot-7-xml-builder` — Guided XML Instance Builder & smart sample value generator
- `#slot-8-xml-io-validator` — XML file/text importer, live XSD validation engine, XML serializer & graphical instance SVG tree
- `#slot-9-bootstrap` — Global wiring, modals, warnings banner, shortcuts & module self-check (`XsdApp.app.runSelfCheck()`)
