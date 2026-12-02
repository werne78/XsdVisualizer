# Technische Gesamtspezifikation: Multi-XSD Visualizer & XML Instance Studio (Single-File HTML App)

> **Zweck dieses Dokuments:** Vollständige, deterministische Konstruktionsbeschreibung einer Offline-Single-File-HTML-Anwendung (`index.html`), optimiert für den schrittweisen Aufbau von Grund auf durch das lokale Sprachmodell **`gemma4:31b`** in einer geschützten Umgebung ohne Internetzugang.
> Dieses Dokument kann in Open WebUI als System-/Wissensdokument hinterlegt werden und bildet den verbindlichen Schnittstellenvertrag für alle Bauphasen in `01_GEMMA4_BUILD_PROMPTS.md`.

---

## 1. System-Rahmenbedingungen & Verbindliche Leitplanken für `gemma4:31b`

1. **Reine Single-File-HTML-Architektur (`index.html`):**
   - Die gesamte Anwendung (HTML5-Struktur, CSS3-Stylesheet, Inline-SVGs und gesamter JavaScript-Code) lebt in einer einzigen Datei `index.html`.
   - Die App muss direkt über das Dateisystem (`file:///.../index.html`) in jedem modernen Desktop-Browser (Chromium/Edge/Firefox) ohne lokalen Webserver lauffähig sein.
2. **100 % Offline / Zero External Dependencies:**
   - **Verboten:** Externe `<script src="...">`, `<link rel="stylesheet" href="...">`, Google Fonts, Tailwind-CDN, D3.js, Vue/React-CDNs, externe Icon-Fonts oder `fetch()`-Aufrufe ins Netzwerk.
   - **Erlaubt & Vorgeschrieben:** Nativer Browser-`DOMParser`, `XMLSerializer`, `FileReader`, `Blob` + `URL.createObjectURL` (für Datei-Downloads), Inline-`<svg>`, CSS Custom Properties (`--var`), CSS Grid/Flexbox und modernes Vanilla JavaScript (ES2022).
3. **Modulare Slot-Architektur für Copy & Paste:**
   - Am Ende des `<body>` befinden sich ein Initialisierungs-Skript (`#slot-0-init`) sowie **9 getrennte `<script>`-Container** (`#slot-1-core` bis `#slot-9-bootstrap`).
   - Jedes Modul wird als IIFE `(function(XsdApp) { 'use strict'; ... })(window.XsdApp);` geschrieben und registriert seine öffentlichen Funktionen ausschließlich auf `window.XsdApp`.
   - Dadurch entstehen keinerlei globale Namenskonflikte, und beim Einfügen aus dem Chat-Interface können geschweifte Klammern benachbarter Module nicht beschädigt werden.
4. **Strikte XML-Namespace-Sicherheit:**
   - XSD-Knoten dürfen **niemals** über fest codierte Tag-Präfixe wie `querySelectorAll('xs\\:element')` oder `node.tagName === 'xs:element'` gesucht werden, da reale Schemata wahlweise `xs:`, `xsd:` oder Default-Namespaces (`xmlns="http://www.w3.org/2001/XMLSchema"`) nutzen.
   - Stattdessen wird **immer** über `node.namespaceURI === 'http://www.w3.org/2001/XMLSchema'` und `node.localName` geprüft.
5. **Vollständigkeitsgebot für Code-Ausgaben:**
   - Keine Auslassungskommentare (`// TODO`, `// restlicher Code bleibt gleich`, `/* ... */`). Jede Funktion muss vollständig implementiert sein.

---

## 2. Gesamtstruktur der Datei `index.html` & Slot-Container

Die Datei `index.html` besitzt exakt folgenden Aufbau:

```html
<!DOCTYPE html>
<html lang="de" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>XSD Visualizer &amp; XML Studio</title>
  <style id="app-styles">
    /* Vollständiges CSS Design-System & 3-Spalten-Workspace (Phase 1) */
  </style>
</head>
<body>
  <!-- App-Header, 3-Spalten-Hauptbereich, Modals, Dropzone, Statusbar (Phase 1) -->

  <script id="slot-0-init">
    /* Initialisierung von window.XsdApp & Event-Bus (Phase 1) */
  </script>
  <script id="slot-1-core">
    /* [PASTE_SLOT_1_CORE] */
  </script>
  <script id="slot-2-parser">
    /* [PASTE_SLOT_2_PARSER] */
  </script>
  <script id="slot-3-resolver">
    /* [PASTE_SLOT_3_RESOLVER] */
  </script>
  <script id="slot-4-inspector">
    /* [PASTE_SLOT_4_INSPECTOR] */
  </script>
  <script id="slot-5-tree-view">
    /* [PASTE_SLOT_5_TREE_VIEW] */
  </script>
  <script id="slot-6-uml-view">
    /* [PASTE_SLOT_6_UML_VIEW] */
  </script>
  <script id="slot-7-xml-builder">
    /* [PASTE_SLOT_7_XML_BUILDER] */
  </script>
  <script id="slot-8-xml-io-validator">
    /* [PASTE_SLOT_8_XML_IO_VALIDATOR] */
  </script>
  <script id="slot-9-bootstrap">
    /* [PASTE_SLOT_9_BOOTSTRAP] */
  </script>
</body>
</html>
```

---

## 3. Globaler Anwendungszustand & Event-Bus (`window.XsdApp`)

### 3.1 Initialobjekt in `#slot-0-init`

```javascript
window.XsdApp = {
  version: '1.0.0',
  constants: {
    XS_NS: 'http://www.w3.org/2001/XMLSchema',
    XSI_NS: 'http://www.w3.org/2001/XMLSchema-instance',
    XML_NS: 'http://www.w3.org/XML/1998/namespace'
  },
  state: {
    files: new Map(),              // Map<string (fileName), XsdFileEntry>
    registry: null,                // SchemaRegistry | null
    selectedId: null,              // string | null (kanonische objId, z. B. "el:{urn:x}Order")
    history: [],                   // string[] (Liste besuchter objIds)
    historyIndex: -1,              // number (Zeiger in history)
    activeMainTab: 'tree',         // 'tree' | 'uml' | 'builder'
    activeInspectorTab: 'doc',     // 'doc' | 'attrs' | 'deps'
    activeBuilderView: 'split',    // 'split' | 'visual' | 'code'
    searchQuery: '',               // string
    explorerFilter: 'all',         // 'all' | 'element' | 'complexType' | 'simpleType' | 'group'
    namespaceFilter: 'all',        // 'all' | string (targetNamespace)
    expandedTreePaths: new Set(),  // Set<string> (aufgeklappte Pfad-IDs im Strukturbaum)
    umlDepth: 1,                   // 1 | 2 (Nachbarschafts-Tiefe im UML-Graphen)
    xmlInstance: null,             // InstanceNode | null (Wurzelknoten im XML-Baukasten)
    selectedInstanceUid: null,     // string | null (aktuell fokussierter Knoten im Baukasten)
    validationIssues: [],          // ValidationIssue[]
    includeDocComments: false      // boolean (XSD-Dokumentation als XML-Kommentare ausgeben)
  },
  bus: {
    _listeners: {},
    on(event, fn) {
      (this._listeners[event] ||= []).push(fn);
    },
    emit(event, payload) {
      (this._listeners[event] || []).forEach(fn => {
        try { fn(payload); } catch (err) { console.error(`[Bus Error: ${event}]`, err); }
      });
    }
  },
  utils: {},
  loader: {},
  parser: {},
  resolver: {},
  inspector: {},
  svgViewport: {},
  treeView: {},
  umlView: {},
  builder: {},
  xmlIO: {},
  app: {}
};
```

### 3.2 Verbindliche Event-Namen auf `XsdApp.bus`

| Event-Name | Payload | Auslöser & Wirkung |
| :--- | :--- | :--- |
| `'schemas:changed'` | `SchemaRegistry` | Nach Laden/Entfernen von XSD-Dateien und Abschluss von `resolver.buildRegistry()`. Aktualisiert Explorer, Warnbanner, Root-Element-Auswahl und aktive Ansicht. |
| `'selection:changed'` | `{ objId: string, fromHistory?: boolean }` | Wenn ein XSD-Objekt angeklickt wird. Aktualisiert Historie, Breadcrumbs, Explorer-Markierung, aktives Diagramm (`tree` / `uml`) und rechten Inspektor. |
| `'ui:mainTabChanged'` | `'tree' \| 'uml' \| 'builder'` | Wechsel des Haupt-Tabs in der mittleren Bühne. |
| `'ui:inspectorTabChanged'` | `'doc' \| 'attrs' \| 'deps'` | Wechsel des Tabs im rechten Detail-Inspektor. |
| `'instance:changed'` | `{ reason: string }` | Jede Änderung an `state.xmlInstance` (Anlegen, Wertänderung, Knoten-Hinzufügen/Löschen, XML-Import). Triggert Live-Validierung, XML-Code-Vorschau und Instanz-SVG. |
| `'instance:selectNode'` | `{ uid: string }` | Klick auf einen Validierungsfehler oder einen Knoten im Instanz-SVG; scrollt und markiert den entsprechenden Editor-Knoten. |
| `'status:notify'` | `{ message: string, level: 'info'\|'warn'\|'error'\|'success' }` | Aktualisiert die untere Statusleiste. |

---

## 4. Verbindliches Datenmodell (JSON-Verträge)

### 4.1 Kanonische Bezeichner (`qnameKey` vs. `objId`)

Da XSD getrennte Namensräume für Elemente, Typen und Gruppen besitzt (ein globales `<xs:element name="Person">` und ein `<xs:complexType name="Person">` dürfen gleichzeitig im selben `targetNamespace` existieren), werden zwei Schlüsselformate strikt unterschieden:

- **`qnameKey`**: `"{namespaceURI}localName"`
  - Beispiel mit Namespace: `"{urn:iso:std:order}OrderType"`
  - Beispiel ohne Namespace (`targetNamespace === ""`): `"{}OrderType"`
- **`objId` (Eindeutige Objekt-ID im `SchemaRegistry`)**: Präfix für die Objektart + `qnameKey`:
  - Globales Element: `"el:" + qnameKey` (z. B. `"el:{urn:ex}Order"`)
  - ComplexType: `"ct:" + qnameKey` (anonym inline: `"ct:{urn:ex}Order$anon_1"`)
  - SimpleType: `"st:" + qnameKey` (anonym inline: `"st:{urn:ex}Price$anon_2"`)
  - Model Group (`xs:group`): `"gr:" + qnameKey`
  - Attribute Group (`xs:attributeGroup`): `"ag:" + qnameKey`
  - Globales Attribut (`xs:attribute`): `"at:" + qnameKey`
  - Eingebauter XSD-Basisdatentyp: `"xs:" + localName` (z. B. `"xs:string"`, `"xs:decimal"`, `"xs:date"`)

### 4.2 Geladene Datei (`XsdFileEntry`)

```javascript
{
  fileName: "order.xsd",              // Basis-Dateiname (ohne Verzeichnispfad, für Abgleich mit schemaLocation)
  rawPath: "schemas/order.xsd",       // Ursprünglicher relativer Pfad falls vorhanden, sonst fileName
  xmlText: "<xs:schema ...>...",      // Rohtext der Datei
  sizeBytes: 14820,                   // Dateigröße
  parseError: null,                   // string | null (falls XML nicht wohlgeformt)
  parsedSchema: ParsedSchema | null   // Ergebnis aus XsdApp.parser.parseXsdDocument()
}
```

### 4.3 Geparstes Einzelschema (`ParsedSchema` – Ausgabe von `slot-2-parser`)

```javascript
{
  fileName: "order.xsd",
  targetNamespace: "urn:example:order", // "" falls kein targetNamespace definiert
  elementFormDefault: "qualified",      // "qualified" | "unqualified"
  attributeFormDefault: "unqualified",
  nsPrefixes: {                         // Alle xmlns-Deklarationen auf <xs:schema>
    "xs": "http://www.w3.org/2001/XMLSchema",
    "tns": "urn:example:order",
    "pty": "urn:example:party"
  },
  imports: [                            // <xs:import> & <xs:include>
    {
      kind: "import",                   // "import" | "include"
      namespace: "urn:example:party",   // bei include = targetNamespace des Elternschemas
      schemaLocation: "party.xsd"       // string | ""
    }
  ],
  documentation: AnnotationDoc,         // Schema-weite <xs:annotation>
  elements: ElementDef[],               // Globale <xs:element>
  complexTypes: ComplexTypeDef[],       // Globale + während des Parsings extrahierte anonyme <xs:complexType>
  simpleTypes: SimpleTypeDef[],         // Globale + anonyme <xs:simpleType>
  groups: GroupDef[],                   // Globale <xs:group name="...">
  attributeGroups: AttrGroupDef[],      // Globale <xs:attributeGroup name="...">
  attributes: AttributeDef[]            // Globale <xs:attribute name="...">
}
```

### 4.4 Annotationen (`AnnotationDoc`)

```javascript
{
  docs: [                               // Array aller <xs:documentation>-Blöcke
    { lang: "de", text: "Bestellkopfdaten des Kunden." }
  ],
  appinfos: [                           // Array aller <xs:appinfo>-Inhalte als getrimmter Text/XML
    "businessRule: BR-104"
  ],
  summary: "Bestellkopfdaten des Kunden." // Zusammengefasster Anzeigetext (erster nicht-leerer Text)
}
```

### 4.5 XSD-Objekt-Definitionen (`ElementDef`, `ComplexTypeDef`, `SimpleTypeDef`, `CompositorNode`, `AttributeDef`)

```javascript
// 1. ElementDef (global oder lokal innerhalb eines Compositors)
{
  id: "el:{urn:example:order}Order",    // Bei lokalen Elementen eindeutige Pfad-ID, z. B. "le:{urn:ex}OrderType/Item[0]"
  kind: "element",
  isGlobal: true,
  isAnonymousType: false,
  name: "Order",                        // localName
  namespace: "urn:example:order",       // Effektiver Namespace (global: targetNamespace; lokal: abhängig von form / elementFormDefault)
  qnameKey: "{urn:example:order}Order",
  sourceFile: "order.xsd",
  typeRef: "{urn:example:order}OrderType", // qnameKey des Zieltyps (oder "{http://www.w3.org/2001/XMLSchema}string")
  resolvedTypeId: "ct:{urn:example:order}OrderType", // Vom Resolver gesetzt: "ct:...", "st:..." oder "xs:..."
  refTarget: null,                      // Falls <xs:element ref="...">: qnameKey des referenzierten globalen Elements
  substitutionGroup: null,              // qnameKey falls vorhanden
  minOccurs: 1,                         // number (>= 0)
  maxOccurs: 1,                         // number | "unbounded"
  defaultValue: null,                   // string | null
  fixedValue: null,                     // string | null
  nillable: false,                      // boolean
  abstract: false,                      // boolean
  documentation: AnnotationDoc
}

// 2. ComplexTypeDef
{
  id: "ct:{urn:example:order}OrderType",
  kind: "complexType",
  isAnonymous: false,
  name: "OrderType",
  namespace: "urn:example:order",
  qnameKey: "{urn:example:order}OrderType",
  sourceFile: "order.xsd",
  abstract: false,
  mixed: false,
  contentType: "elementOnly",           // "empty" | "simpleContent" | "elementOnly" | "mixed"
  derivationMethod: null,               // null | "extension" | "restriction"
  baseTypeQName: null,                  // qnameKey des Basistyps falls abgeleitet
  resolvedBaseTypeId: null,             // Vom Resolver gesetzt ("ct:...", "st:...", "xs:...")
  ownRootCompositor: CompositorNode | null, // Eigene Struktur (sequence / choice / all / groupRef)
  ownAttributes: AttributeDef[],        // Eigene direkte <xs:attribute>
  ownAttrGroupRefs: string[],           // qnameKeys referenzierter <xs:attributeGroup ref="...">
  hasAnyAttribute: false,               // <xs:anyAttribute> vorhanden
  // --- Vom Resolver (slot-3-resolver) berechnete effektive Felder (inkl. Vererbung & Gruppen): ---
  effectiveCompositor: CompositorNode | null,
  effectiveAttributes: AttributeDef[],  // Zusammengeführte Attribute (geerbte + eigene, inkl. aufgelöster attributeGroups)
  simpleContentTypeId: null,            // Bei contentType === "simpleContent": aufgelöste Basis-SimpleType/XS-ID
  documentation: AnnotationDoc
}

// 3. CompositorNode (Baumstruktur der Partikel in einem ComplexType oder einer Group)
{
  nodeId: "comp_1",
  compositor: "sequence",               // "sequence" | "choice" | "all"
  minOccurs: 1,
  maxOccurs: 1,                         // number | "unbounded"
  documentation: AnnotationDoc,
  items: [                              // Geordnete Kind-Partikel:
    // Entweder Element-Partikel:
    //   { itemKind: "element", element: ElementDef, inheritedFrom?: string }
    // Oder verschachtelter Compositor:
    //   { itemKind: "compositor", compositorNode: CompositorNode, inheritedFrom?: string }
    // Oder Gruppen-Referenz (wird im Resolver aufgelöst zu den Items der Gruppe):
    //   { itemKind: "groupRef", refQName: "{urn:ex}AddressGroup", minOccurs: 1, maxOccurs: 1 }
    // Oder Wildcard (<xs:any>):
    //   { itemKind: "any", namespaceConstraint: "##any", processContents: "lax", minOccurs: 0, maxOccurs: "unbounded" }
  ]
}

// 4. SimpleTypeDef
{
  id: "st:{urn:example:common}CurrencyCodeType",
  kind: "simpleType",
  isAnonymous: false,
  name: "CurrencyCodeType",
  namespace: "urn:example:common",
  qnameKey: "{urn:example:common}CurrencyCodeType",
  sourceFile: "common.xsd",
  variety: "restriction",               // "restriction" | "list" | "union"
  baseTypeQName: "{http://www.w3.org/2001/XMLSchema}string",
  resolvedBaseTypeId: "xs:string",      // Vom Resolver gesetzt
  primitiveBuiltIn: "string",           // Ultimativer XSD-Grundtyp ("string", "decimal", "integer", "boolean", "date", ...)
  itemTypeQName: null,                  // Bei variety === "list"
  memberTypeQNames: [],                 // Bei variety === "union"
  facets: {
    enumerations: [                     // Array von { value: "EUR", doc: "Euro" }
      { value: "EUR", doc: "Euro" }
    ],
    patterns: [],                       // string[] (alle xs:pattern Ausdrücke, inkl. geerbter)
    minLength: null,                    // number | null
    maxLength: null,                    // number | null
    exactLength: null,                  // number | null
    minInclusive: null,                 // string | null
    maxInclusive: null,                 // string | null
    minExclusive: null,                 // string | null
    maxExclusive: null,                 // string | null
    totalDigits: null,                  // number | null
    fractionDigits: null,               // number | null
    whiteSpace: null                    // "preserve" | "replace" | "collapse" | null
  },
  documentation: AnnotationDoc
}

// 5. AttributeDef
{
  id: "attr_id",
  kind: "attribute",
  name: "currency",
  namespace: "",                        // i. d. R. "" (unqualified), außer form="qualified" oder globales ref-Attribut
  qnameKey: "{}currency",
  sourceFile: "order.xsd",
  refTarget: null,                      // qnameKey falls <xs:attribute ref="...">
  typeRef: "{urn:example:common}CurrencyCodeType",
  resolvedTypeId: "st:{urn:example:common}CurrencyCodeType",
  use: "required",                      // "optional" | "required" | "prohibited"
  defaultValue: null,
  fixedValue: null,
  inheritedFrom: null,                  // objId des Basistyps oder der AttributeGroup, falls geerbt
  documentation: AnnotationDoc
}

// 6. GroupDef & AttrGroupDef
{
  id: "gr:{urn:example:common}AuditFieldsGroup",
  kind: "group",                        // bzw. "attributeGroup"
  name: "AuditFieldsGroup",
  namespace: "urn:example:common",
  qnameKey: "{urn:example:common}AuditFieldsGroup",
  sourceFile: "common.xsd",
  rootCompositor: CompositorNode | null,// (nur bei kind === "group")
  attributes: AttributeDef[],           // (nur bei kind === "attributeGroup")
  attrGroupRefs: string[],              // (nur bei kind === "attributeGroup")
  documentation: AnnotationDoc
}
```

### 4.6 Zentrales Schema-Register (`SchemaRegistry` – Ausgabe von `slot-3-resolver`)

```javascript
{
  objectsById: Map<string, ObjectDef>,      // Alle globalen & anonymen Objekte nach objId ("el:...", "ct:...", "st:...", "gr:...", "ag:...", "at:...")
  elementsByQName: Map<string, ElementDef>, // Schneller Lookup für globale Elemente
  typesByQName: Map<string, ComplexTypeDef | SimpleTypeDef>, // Schneller Lookup für benannte Typen
  groupsByQName: Map<string, GroupDef>,
  attrGroupsByQName: Map<string, AttrGroupDef>,
  globalAttributesByQName: Map<string, AttributeDef>,
  namespaces: Map<string, string>,          // Map<namespaceURI, bevorzugtesPräfix> (z. B. "urn:example:order" -> "ord")
  unresolvedImports: [                      // Fehlende XSD-Dateien zur Warnanzeige
    { fromFile: "order.xsd", kind: "import", namespace: "urn:example:tax", schemaLocation: "tax.xsd" }
  ],
  unresolvedRefs: [                         // Nicht auflösbare Typ-/Element-/Gruppen-Referenzen
    { fromObjId: "ct:{urn:ex}OrderType", refKind: "type", targetQName: "{urn:ex:tax}TaxType" }
  ],
  deps: Map<string, {                       // Bidirektionaler Abhängigkeits-Index je objId:
    baseTypeId: string | null,              // Direkter Basistyp (bei Typen)
    subtypeIds: string[],                   // Direkte abgeleitete Typen (extension / restriction)
    uses: Array<{ targetId: string, relation: string, label: string }>,   // Ausgehende Referenzen ("type", "element", "attribute", "group", "base")
    usedBy: Array<{ sourceId: string, relation: string, label: string }>  // Eingehende Verwender ("Wo verwendet?")
  }>
}
```

### 4.7 XML-Instanz-Baum & Validierung (`InstanceNode` & `ValidationIssue` – Slots 7 & 8)

```javascript
// Knoten einer exemplarisch gebauten oder importierten XML-Struktur
{
  uid: "inst_1",                        // Eindeutige Laufzeit-ID im Baukasten
  localName: "Order",
  namespace: "urn:example:order",
  qnameKey: "{urn:example:order}Order",
  schemaElement: ElementDef | null,     // Verknüpfte ElementDef (null bei unbekanntem Element aus XML-Import)
  schemaTypeId: "ct:{urn:example:order}OrderType", // Aufgelöste Typ-ID (oder per xsi:type überschrieben)
  xsiTypeOverride: null,                // Optional gewählter abgeleiteter ComplexType (objId)
  isUnknown: false,                     // true, wenn Knoten beim XML-Import nicht im XSD gefunden wurde
  textValue: "",                        // Blattwert bei SimpleType / simpleContent / mixed
  choiceSelections: {                   // Map<compositorNodeId, indexDesGewähltenZweigs>
    "comp_4": 0
  },
  attributes: [                         // Alle möglichen + gesetzten Attribute am Element
    {
      name: "currency",
      namespace: "",
      enabled: true,                    // Bei use==="required" immer true; bei optional per Checkbox schaltbar
      value: "EUR",
      schemaAttr: AttributeDef | null,  // null falls unbekanntes Attribut aus XML-Import
      isUnknown: false
    }
  ],
  children: InstanceNode[]              // Geordnete Kind-Element-Instanzen
}

// Einzelnes Validierungsergebnis
{
  severity: "error",                    // "error" | "warning"
  instanceUid: "inst_4",                // Verweist direkt auf den betroffenen InstanceNode im Baukasten
  path: "/Order/PaymentMethod",         // Lesbarer XPath-ähnlicher Pfad
  code: "FACET_ENUM",                   // Fehlercode (z. B. MISSING_REQUIRED, MAX_OCCURS, CHOICE_CONFLICT, ATTR_REQUIRED, FACET_PATTERN, UNKNOWN_ELEMENT)
  message: "Wert 'CHF' ist nicht in der erlaubten Aufzählung (EUR, USD, GBP) enthalten."
}
```

---

## 5. Benutzeroberfläche, Layout & Verbindlicher DOM-ID-Katalog

### 5.1 Visuelles Design-System (CSS Custom Properties)

Die Anwendung nutzt ein klares, kontraststarkes 3-Spalten-IDE-Layout (`100vh`, kein Seiten-Scrollen des Gesamt-Fensters; jede Spalte scrollt unabhängig) mit umschaltbarem Dark- und Light-Theme über `html[data-theme="dark"]` und `html[data-theme="light"]`:

- **Dark Theme (Standard):**
  - `--bg-app: #0f172a`, `--bg-panel: #1e293b`, `--bg-elevated: #334155`, `--bg-canvas: #0b1120`
  - `--text-main: #f8fafc`, `--text-muted: #94a3b8`, `--border: #334155`
  - Objekt-Farbcodierung (konsistent in Badges, Explorer, Strukturbaum und UML-Graph):
    - Element (`el`): `--clr-el: #3b82f6` (Blau)
    - ComplexType (`ct`): `--clr-ct: #8b5cf6` (Violett)
    - SimpleType (`st`): `--clr-st: #10b981` (Smaragdgrün)
    - Group / AttrGroup (`gr`/`ag`): `--clr-gr: #f59e0b` (Amber)
    - Attribute (`at`): `--clr-at: #06b6d4` (Cyan)
    - Fehler / Pflichtverletzung: `--clr-err: #ef4444` (Rot), Warnung: `--clr-warn: #f59e0b` (Gelb)
- **Light Theme:**
  - `--bg-app: #f1f5f9`, `--bg-panel: #ffffff`, `--bg-elevated: #e2e8f0`, `--bg-canvas: #f8fafc`
  - `--text-main: #0f172a`, `--text-muted: #475569`, `--border: #cbd5e1`

### 5.2 Vollständige Tabelle aller verbindlichen DOM-IDs

Jedes Modul greift exakt über diese IDs auf das DOM zu:

| Bereich | DOM-ID | HTML-Tag | Funktion |
| :--- | :--- | :--- | :--- |
| **Header / Datei-Aktionen** | `#btn-upload-xsd` | `<button>` | Öffnet den versteckten Datei-Dialog `#input-xsd-files`. |
| | `#input-xsd-files` | `<input type="file">` | `multiple accept=".xsd,.xml"` zum Laden beliebig vieler XSDs. |
| | `#btn-load-demo` | `<button>` | Lädt das eingebaute synthetische Multi-XSD-Beispiel. |
| | `#btn-manage-files` | `<button>` | Öffnet `#modal-files` (Dateiliste & fehlende Imports). |
| | `#btn-clear-all` | `<button>` | Setzt alle geladenen Schemata & Instanzen zurück. |
| | `#btn-theme-toggle` | `<button>` | Schaltet `data-theme` zwischen `dark` und `light` um. |
| **Header / Navigation** | `#nav-btn-back` | `<button>` | Springt in `state.history` einen Schritt zurück. |
| | `#nav-btn-forward` | `<button>` | Springt in `state.history` einen Schritt vor. |
| | `#nav-breadcrumbs` | `<div>` | Klickbare Breadcrumb-Leiste der zuletzt fokussierten Objekte. |
| | `#banner-warnings` | `<div>` | Gelbes/rotes Info-Banner bei fehlenden `<xs:import>`-Dateien oder Parse-Fehlern. |
| **Linke Sidebar (Explorer)** | `#explorer-search` | `<input type="search">` | Echtzeit-Volltextsuche über Objektname und Dokumentation. |
| | `#explorer-ns-select` | `<select>` | Filter nach `targetNamespace` / Quelldatei (`all` als Standard). |
| | `#explorer-type-filters` | `<div>` | Enthält Filter-Buttons mit `data-filter="all\|element\|complexType\|simpleType\|group"`. |
| | `#explorer-stats` | `<div>` | Zeigt Anzahl gefundener/gesamter Objekte. |
| | `#explorer-list` | `<div>` | Scrollbare Ergebnisliste; Einträge tragen `data-obj-id="..."`. |
| **Mittlere Bühne (Tabs)** | `#tab-main-tree` | `<button>` | `data-main-tab="tree"` – Ansicht 1: Horizontaler XSD-Strukturbaum. |
| | `#tab-main-uml` | `<button>` | `data-main-tab="uml"` – Ansicht 2: Typ-Abhängigkeitsgraph (UML). |
| | `#tab-main-builder` | `<button>` | `data-main-tab="builder"` – Ansicht 3: Exemplarischer XML-Baukasten. |
| **Diagramm-Bühne** | `#panel-main-diagram` | `<section>` | Sichtbar bei `tree` und `uml`. |
| | `#diagram-toolbar` | `<div>` | Werkzeugleiste über der SVG-Fläche. |
| | `#btn-zoom-in` / `#btn-zoom-out` / `#btn-zoom-fit` | `<button>` | Zoom +25 %, Zoom -25 %, Auf Sichtbereich einpassen. |
| | `#btn-expand-all` / `#btn-collapse-all` | `<button>` | Im Modus `tree`: Alle Zweige bis Tiefe 3 aufklappen / auf Wurzel einklappen. |
| | `#uml-depth-select` | `<select>` | Im Modus `uml`: Auswahl `1` (1 Hop) oder `2` (2 Hops). |
| | `#btn-export-svg` | `<button>` | Exportiert `#diagram-svg` als eigenständige `.svg`-Datei. |
| | `#btn-start-xml-from-selected` | `<button>` | Übergibt das aktuell gewählte Element (oder ein passendes Element des gewählten Typs) an den XML-Baukasten und wechselt zu `#tab-main-builder`. |
| | `#diagram-svg-container` | `<div>` | Pan-&-Zoom-Viewport; enthält `#diagram-svg`, `#diagram-empty-state` und `#diagram-tooltip`. |
| | `#diagram-svg` | `<svg>` | Zeichenfläche für Strukturbaum und UML-Graph; enthält `<g id="diagram-viewport">`. |
| | `#diagram-empty-state` | `<div>` | Hinweis mit Upload-/Demo-Button, solange keine XSD geladen ist. |
| | `#diagram-tooltip` | `<div>` | Schwebendes Kurzinfo-Popup bei Hover über Knoten im SVG. |
| **XML-Baukasten-Bühne** | `#panel-main-builder` | `<section>` | Sichtbar bei `activeMainTab === 'builder'`. |
| | `#builder-root-select` | `<select>` | Auswahl aller globalen `<xs:element>` als Wurzelknoten. |
| | `#btn-builder-init-required` | `<button>` | Erzeugt neue XML-Instanz nur mit Pflichtelementen & Pflichtattributen. |
| | `#btn-builder-generate-sample` | `<button>` | Erzeugt Beispiel-XML inkl. gültiger Musterwerte für alle Pflicht- & ersten Choice-Felder. |
| | `#btn-builder-import-xml` | `<button>` | Öffnet `#modal-xml-import` zum Laden/Einfügen bestehender XML-Daten. |
| | `#btn-builder-validate` | `<button>` | Führt Vollvalidierung aus und klappt `#builder-validation-drawer` ein/aus. |
| | `#chk-builder-comments` | `<input type="checkbox">` | Schaltet XSD-Dokumentations-Kommentare im generierten XML ein/aus. |
| | `#builder-view-modes` | `<div>` | Buttons mit `data-builder-view="split\|visual\|code"`. |
| | `#btn-copy-xml` / `#btn-download-xml` | `<button>` | Kopiert generiertes XML in die Zwischenablage / lädt `.xml`-Datei herunter. |
| | `#builder-tree-editor` | `<div>` | Linke Baukasten-Hälfte: Interaktiver Formular- und Strukturbaum-Editor. |
| | `#builder-preview-pane` | `<div>` | Rechte Baukasten-Hälfte: Enthält `#builder-xml-code-wrap` und `#builder-visual-svg-wrap`. |
| | `#builder-xml-output` | `<code>` | Formatierter XML-Ausgabetext (innerhalb von `#builder-xml-code-wrap`). |
| | `#builder-instance-svg` | `<svg>` | Grafischer Instanzbaum der eigenen XML-Struktur (enthält `<g id="instance-svg-viewport">`, innerhalb von `#builder-visual-svg-wrap`). |
| | `#builder-validation-drawer` | `<div>` | Ausklappbare Fußleiste im Baukasten mit `#validation-summary-badge` und `#validation-issues-list`. |
| **Rechter Detail-Inspektor** | `#inspector-header` | `<div>` | Objekt-Typ-Badge, Name, Namespace und Quell-XSD des gewählten Objekts. |
| | `#tab-insp-doc` / `#tab-insp-attrs` / `#tab-insp-deps` | `<button>` | `data-insp-tab="doc\|attrs\|deps"` – Umschaltung der 3 Inspektor-Reiter. |
| | `#inspector-content` | `<div>` | Scrollbarer Inhaltsbereich des rechten Inspektors. |
| **Modals & Statusleiste** | `#dropzone-overlay` | `<div>` | Vollbild-Ablagefläche bei Drag & Drop von `.xsd`- oder `.xml`-Dateien. |
| | `#modal-files` | `<div>` | Datei-Dialog mit `#files-table-body`, `#missing-imports-list`, `#btn-modal-files-add`, `#btn-modal-files-close`. |
| | `#modal-xml-import` | `<div>` | XML-Import-Dialog mit `#input-xml-file`, `#textarea-xml-import`, `#xml-import-error`, `#btn-confirm-xml-import`, `#btn-cancel-xml-import`. |
| | `#status-files-count` / `#status-objects-count` / `#status-validation-state` / `#status-message` | `<span>` | Anzeigefelder in der unteren Statusleiste. |

---

## 6. Verbindliche Modul-Schnittstellen auf `window.XsdApp`

Damit jedes `<script id="slot-...">`-Modul unabhängig generiert und getestet werden kann, sind folgende Methodensignaturen auf `window.XsdApp` verbindlich festgelegt:

### 6.1 `XsdApp.utils` & `XsdApp.loader` (`#slot-1-core`)

```javascript
XsdApp.utils = {
  uid(prefix = 'id'): string,                                   // Erzeugt eindeutige Laufzeit-ID ("id_1", "id_2", ...)
  escapeHtml(str): string,                                      // Maskiert &, <, >, ", '
  escapeXml(str): string,                                       // Maskiert &, <, >, ", ' für XML-Ausgabe
  makeQNameKey(ns, localName): string,                          // Gibt `{${ns || ''}}${localName}` zurück
  parseQNameKey(qnameKey): { namespace: string, localName: string },
  resolveQNameOnNode(xmlElement, rawQName, defaultNs = ''): string,
    // Zerlegt "pfx:Name" oder "Name", ermittelt URI via xmlElement.lookupNamespaceURI(prefix)
    // (ohne Präfix: xmlElement.lookupNamespaceURI(null) || defaultNs) und liefert qnameKey zurück.
  getXsChildren(parentEl, localNameFilter = null): Element[],
    // Liefert direkte Kind-Elemente mit namespaceURI === XS_NS (optional gefiltrert auf localName oder Array von localNames).
  getFirstXsChild(parentEl, localName): Element | null,
  formatCardinality(minOccurs, maxOccurs): string,              // z. B. "1..1", "0..1", "0..*", "1..5"
  downloadTextFile(fileName, content, mimeType = 'application/xml'): void
};

XsdApp.loader = {
  initDragAndDrop(): void,                                      // Registriert globales Drag-&-Drop-Overlay (#dropzone-overlay)
  loadFileList(fileList): Promise<void>,                        // Liest mehrere File-Objekte (.xsd -> Schema-Pool, .xml -> öffnet XML-Import)
  addXsdText(fileName, xmlText, rawPath = fileName): void,      // Fügt einzelne XSD-Textdatei in state.files ein
  removeFile(fileName): void,                                   // Entfernt Datei aus state.files und baut Registry neu
  clearAll(): void,                                             // Leert state.files, state.registry, state.xmlInstance
  rebuildAll(): void,                                           // Parst alle neuen Dateien, ruft XsdApp.resolver.buildRegistry() & emittiert 'schemas:changed'
  loadDemoSchemas(): void                                       // Lädt eingebautes 2-Datei-Demo-Schema (common.xsd + order.xsd)
};
```

### 6.2 `XsdApp.parser` (`#slot-2-parser`)

```javascript
XsdApp.parser = {
  parseXsdDocument(fileName, xmlText): { parsedSchema: ParsedSchema | null, error: string | null },
  parseAnnotation(xsEl): AnnotationDoc
};
```

### 6.3 `XsdApp.resolver` (`#slot-3-resolver`)

```javascript
XsdApp.resolver = {
  buildRegistry(filesMap): SchemaRegistry,
  getObject(objId): ObjectDef | null,
  findGlobalElements(): ElementDef[],                           // Sortierte Liste aller globalen Elemente (nicht-abstrakt zuerst)
  getEffectiveObjectModel(objId): {
    obj: ObjectDef,
    targetType: ComplexTypeDef | SimpleTypeDef | null,
    builtInTypeName: string | null,
    compositor: CompositorNode | null,
    attributes: AttributeDef[],
    facets: object | null
  }
};
```

### 6.4 `XsdApp.inspector` (`#slot-4-inspector`)

```javascript
XsdApp.inspector = {
  init(): void,                                                 // Bindet Suchfeld, Filter, History-Buttons, Inspektor-Tabs
  selectObject(objId, options = { pushHistory: true }): void,   // Setzt state.selectedId, pflegt History & emittiert 'selection:changed'
  goBack(): void,
  goForward(): void,
  renderExplorer(): void,                                       // Aktualisiert #explorer-ns-select, #explorer-stats, #explorer-list
  renderBreadcrumbs(): void,                                    // Aktualisiert #nav-breadcrumbs & Back/Forward-Disabled-Status
  renderInspector(): void                                       // Aktualisiert #inspector-header & #inspector-content
};
```

### 6.5 `XsdApp.svgViewport` & `XsdApp.treeView` (`#slot-5-tree-view`)

```javascript
XsdApp.svgViewport = {
  mainCtrl: null,                                               // Gemeinsame Viewport-Instanz für #diagram-svg ('diagram-viewport')
  createController(svgEl, viewportGroupId): {
    zoomIn(): void,
    zoomOut(): void,
    fitToScreen(padding = 40): void,
    setTransform(x, y, scale): void,
    exportSvg(fileName): void
  }
};

XsdApp.treeView = {
  init(): void,
  render(rootObjId): void,                                      // Zeichnet horizontalen XSD-Strukturbaum in #diagram-svg
  expandAll(maxDepth = 3): void,
  collapseAll(): void
};
```

### 6.6 `XsdApp.umlView` (`#slot-6-uml-view`)

```javascript
XsdApp.umlView = {
  init(): void,
  render(focusObjId, depth = 1): void                           // Zeichnet geschichteten UML-Typ-Abhängigkeitsgraphen in #diagram-svg
};
```

### 6.7 `XsdApp.builder` (`#slot-7-xml-builder`)

```javascript
XsdApp.builder = {
  init(): void,
  populateRootSelect(): void,                                   // Füllt #builder-root-select mit globalen Elementen
  startFromObject(objId, withSampleValues = false): void,       // Öffnet Element (oder passendes Träger-Element für Typ) im Baukasten
  createInstanceTree(elementDef, options = { populateSamples: false, visitedTypes: new Set(), depth: 0 }): InstanceNode,
  generateSampleValue(typeIdOrObj, schemaElOrAttr = null): string, // Erzeugt validen Beispielwert unter Beachtung von Enums & Facets
  renderEditor(): void,                                         // Rendert interaktiven Baum-Editor in #builder-tree-editor
  focusInstanceNode(uid): void                                  // Hebt Knoten mit data-instance-uid hervor und scrollt ihn in Sicht
};
```

### 6.8 `XsdApp.xmlIO` (`#slot-8-xml-io-validator`)

```javascript
XsdApp.xmlIO = {
  init(): void,
  serializeToXml(rootInstance, options = { includeComments: false }): string,
  validateInstance(rootInstance): ValidationIssue[],
  importXmlText(xmlText): { instance: InstanceNode | null, parseError: string | null },
  renderPreviewAndValidation(): void,                           // Aktualisiert #builder-xml-output, #builder-instance-svg & #builder-validation-drawer
  renderInstanceSvg(rootInstance): void                         // Zeichnet grafischen Instanzbaum in #builder-instance-svg
};
```

### 6.9 `XsdApp.app` (`#slot-9-bootstrap`)

```javascript
XsdApp.app = {
  init(): void,                                                 // Startet alle Module nach DOMContentLoaded
  switchMainTab(tabName): void,                                 // 'tree' | 'uml' | 'builder'
  renderWarningsBanner(): void,                                 // Zeigt Parse-Fehler & fehlende xs:import / xs:include Dateien
  renderFilesModal(): void,                                     // Befüllt #modal-files
  runSelfCheck(): { ok: boolean, missingModules: string[] }     // Prüft, ob alle Slots 1..8 sauber registriert sind
};
```

---

## 7. Detaillierte Algorithmen & Fachlogik je Modul

### 7.1 Multi-File-Loader & QName-Auflösung (`#slot-1-core`)

1. **Datei-Drop & Datei-Auswahl:**
   - Zieht der Nutzer mehrere Dateien in das Fenster (`dragover` / `drop` auf `window`), öffnet sich `#dropzone-overlay`.
   - Beim Ablegen werden Dateien anhand der Endung getrennt:
     - `.xsd`-Dateien (oder `.xml`-Dateien mit Wurzelelement `<schema>` im Namespace `XS_NS`) wandern in `state.files`. Existiert bereits eine Datei gleichen `fileName`s, wird sie aktualisiert (ermöglicht einfaches Nachladen oder Korrigieren einzelner Schemata).
     - Eine einzelne `.xml`-Instanzdatei (Wurzelelement nicht `XS_NS:schema`) öffnet automatisch den XML-Baukasten und übergibt den Text an `XsdApp.xmlIO.importXmlText(xmlText)`.
2. **Präzise QName-Auflösung (`resolveQNameOnNode`):**
   - Ein XSD-Attribut wie `type="pty:PartyType"` oder `base="OrderBaseType"` wird am jeweiligen XML-DOM-Knoten aufgelöst:
     - Hat `rawQName` einen Doppelpunkt (`prefix:local`), wird `ns = xmlElement.lookupNamespaceURI(prefix) || ''` bestimmt.
     - Hat `rawQName` **keinen** Doppelpunkt, gilt in XSD für Referenzen (`type`, `base`, `ref`, `itemType`) der Default-XML-Namespace des Dokuments (`xmlElement.lookupNamespaceURI(null)`). Falls dieser leer ist und das Schema keinen Default-Namespace gesetzt hat, fällt er auf `''` zurück (Chameleon-/No-Namespace-Schema).
     - Ergebnis ist immer `"{ns}local"`.

### 7.2 Präfix-agnostischer XSD-Parser (`#slot-2-parser`)

1. **DOM-Erzeugung & Fehlerprüfung:**
   - `new DOMParser().parseFromString(xmlText, 'application/xml')`.
   - Prüfung auf `doc.querySelector('parsererror')` (bzw. `getElementsByTagName('parsererror')[0]`). Falls vorhanden, wird der Fehlertext lesbar extrahiert und als `error` zurückgegeben.
   - Wurzelelement prüfen: `root.namespaceURI === XS_NS && root.localName === 'schema'`.
2. **Extraktion globaler & anonymer Definitionen:**
   - `targetNamespace = root.getAttribute('targetNamespace') || ''`.
   - `elementFormDefault = root.getAttribute('elementFormDefault') || 'unqualified'`.
   - Alle `xmlns`- und `xmlns:pfx`-Attribute auf `<xs:schema>` werden in `nsPrefixes` gesammelt.
   - **`<xs:import>` & `<xs:include>`:**
     - Bei `include`: `namespace = targetNamespace`.
     - Bei `import`: `namespace = el.getAttribute('namespace') || ''`.
     - `schemaLocation = el.getAttribute('schemaLocation') || ''`.
   - **Anonyme Inline-Typen sauber registrieren:**
     - Enthält ein `<xs:element name="LineItem">` kein `type="..."`, sondern direkt ein Kind `<xs:complexType>` oder `<xs:simpleType>`, erzeugt der Parser dafür eine synthetische Typ-Definition (`isAnonymous: true`, `id: "ct:{tns}ParentPath$LineItemType"`) und legt sie ebenfalls in `parsedSchema.complexTypes` bzw. `simpleTypes` ab. Das Element erhält `resolvedTypeId` direkt auf diese synthetische ID. Dadurch behandelt der gesamte Rest der App (Strukturbaum, Inspektor, XML-Baukasten, Validator) benannte und anonyme Typen vollkommen einheitlich!
   - **`complexType`-Inhaltsvarianten vollständig abdecken:**
     - Fall A – Direktes Modell: Kind ist `sequence`, `choice`, `all` oder `group` + direkte `attribute` / `attributeGroup`.
     - Fall B – `<xs:complexContent>` mit `<xs:extension base="...">` oder `<xs:restriction base="...">`: speichert `derivationMethod`, `baseTypeQName`, den eigenen Compositor innerhalb von `extension`/`restriction` sowie die dortigen `attribute`/`attributeGroup`.
     - Fall C – `<xs:simpleContent>` mit `<xs:extension base="...">` oder `<xs:restriction base="...">`: setzt `contentType = 'simpleContent'`, speichert `baseTypeQName`, Attribute und eventuelle Facets (falls `restriction` auf einem `simpleContent` liegt, wird ein synthetischer `SimpleTypeDef` für die Facets angelegt oder die Facets am Typ vermerkt).
   - **`simpleType`-Varianten abdecken:**
     - `<xs:restriction base="...">`: liest alle Facet-Kinder (`enumeration` inkl. eigener `<xs:annotation>` pro Enum-Wert!, `pattern`, `minLength`, `maxLength`, `length`, `minInclusive`, `maxInclusive`, `minExclusive`, `maxExclusive`, `totalDigits`, `fractionDigits`, `whiteSpace`).
     - `<xs:list itemType="...">` (oder anonymes Kind-`simpleType`): `variety = 'list'`.
     - `<xs:union memberTypes="...">` (Leerzeichen-getrennte Liste von QNames + optionale anonyme Kind-`simpleType`s): `variety = 'union'`.

### 7.3 Cross-File-Resolver & Abhängigkeits-Index (`#slot-3-resolver`)

1. **Zusammenführen mehrerer Dateien (Multi-File Merge):**
   - Alle `ParsedSchema`-Objekte aus `state.files` werden in einem gemeinsamen `SchemaRegistry` zusammengeführt.
   - **Chameleon-Include-Unterstützung:** Bindet Schema A (`targetNamespace="urn:a"`) per `<xs:include schemaLocation="base.xsd">` eine Datei `base.xsd` ohne eigenen `targetNamespace` (`""`) ein, werden deren Definitionen zusätzlich unter `"urn:a"` registriert, damit Referenzen innerhalb von `"urn:a"` nahtlos aufgelöst werden.
   - **Prüfung fehlender Imports/Includes:** Für jeden Eintrag in `parsedSchema.imports` wird geprüft, ob entweder eine Datei mit passendem Basis-Dateinamen (`schemaLocation.split('/').pop()`) in `state.files` geladen ist oder (bei `import`) bereits ein Schema für `import.namespace` existiert (Ausnahme: Standard-Namespaces `XML_NS`, `XS_NS`, `XSI_NS`). Fehlt sie, landet ein Eintrag in `registry.unresolvedImports`.
2. **Auflösung von Referenzen & Vererbung (Zyklussicher über `visited = new Set()`):**
   - **Element-`ref`:** Hat ein lokales `ElementDef` ein `refTarget`, übernimmt es `name`, `namespace`, `typeRef`, `resolvedTypeId`, `nillable` und (falls lokal leer) `documentation` vom globalen Ziel-Element, behält aber sein lokales `minOccurs`/`maxOccurs`!
   - **Attribut-`ref`:** Analog für `<xs:attribute ref="...">` (lokales `use`, `defaultValue`, `fixedValue` überschreiben ggf. das globale Attribut).
   - **`SimpleType`-Kette & Facet-Vererbung:** Verfolgt `baseTypeQName` rekursiv (mit `visited`-Schutz) bis zum eingebauten XSD-Typ (`xs:string`, `xs:decimal`, `xs:integer`, `xs:boolean`, `xs:date`, etc.) und setzt `primitiveBuiltIn`. Hat ein abgeleiteter `SimpleType` keine eigenen `patterns`, erbt er `patterns` vom Basistyp; `minLength`/`maxLength`-Schranken werden zusammengeführt.
   - **`ComplexType`-Vererbung (`effectiveCompositor` & `effectiveAttributes`):**
     - Zuerst werden alle `ownAttrGroupRefs` rekursiv (mit `visited`-Set) zu `AttributeDef[]` entfaltet.
     - Besitzt der Typ einen `baseTypeQName`:
       - Ist die Basis ein `ComplexType`:
         - Bei `derivationMethod === 'extension'`:
           - Attribute: Geerbte `effectiveAttributes` des Basistyps (markiert mit `inheritedFrom: baseType.id`) + eigene Attribute (eigene überschreiben gleichnamige geerbte). Attribute mit `use === 'prohibited'` werden herausgefiltert.
           - Inhaltsmodell (`effectiveCompositor`): Besitzen sowohl Basistyp als auch Subtyp einen Compositor, erzeugt der Resolver einen übergeordneten `sequence`-Compositor `[base.effectiveCompositor, ownExpandedCompositor]`. Besitzt nur einer von beiden einen Compositor, wird dieser direkt genutzt.
         - Bei `derivationMethod === 'restriction'`:
           - Inhaltsmodell: Der eigene Compositor ersetzt das Basis-Inhaltsmodell (`ownExpandedCompositor`).
           - Attribute: Geerbte Attribute bleiben erhalten, sofern sie nicht durch eigene redefiniert oder mit `use="prohibited"` ausgeschlossen wurden.
       - Ist die Basis ein `SimpleType` oder `xs:*` (`simpleContent`): `simpleContentTypeId` verweist auf diesen Typ; `effectiveAttributes` sammelt alle eigenen + `attributeGroup`-Attribute.
   - **Gruppen-Auflösung (`groupRef`):** Jedes `{ itemKind: 'groupRef' }` innerhalb eines `CompositorNode` wird durch den `rootCompositor` der referenzierten `GroupDef` ersetzt (unter Übernahme von `minOccurs`/`maxOccurs` der Gruppenreferenz; Schutz gegen rekursive Gruppen über `visitedGroups`).
3. **Aufbau des bidirektionalen Abhängigkeits-Index (`registry.deps`):**
   - Für jedes Objekt im `SchemaRegistry` wird ein Eintrag `{ baseTypeId, subtypeIds, uses, usedBy }` angelegt.
   - `addDep(sourceId, targetId, relation, label)` trägt gleichzeitig `uses` bei `sourceId` und `usedBy` bei `targetId` ein (Duplikate nach `sourceId + targetId + relation + label` werden vermieden).
   - Erfasste Relationen:
     - `'base'` (`extends` / `restricts` → füllt zugleich `baseTypeId` und beim Ziel `subtypeIds`)
     - `'elementType'` (Element nutzt ComplexType/SimpleType)
     - `'childElement'` (ComplexType/Group enthält lokales oder referenziertes Element → verknüpft zusätzlich direkt mit dem Typ des Kind-Elements für schnelle Typ-Graph-Navigation!)
     - `'attributeType'` (ComplexType/AttrGroup nutzt SimpleType für ein Attribut `@attrName`)
     - `'groupRef'` / `'attrGroupRef'` (Verwendung von Gruppen).

### 7.4 Linker Explorer, Historie & Rechter Inspektor (`#slot-4-inspector`)

1. **Objekt-Explorer (`#explorer-list`):**
   - Filtert `registry.objectsById` nach:
     - `state.namespaceFilter` (`'all'` oder exakter `namespace`)
     - `state.explorerFilter` (`'all'`, `'element'`, `'complexType'`, `'simpleType'`, `'group'` [umfasst `group` + `attributeGroup`])
     - `state.searchQuery` (case-insensitive Treffer in `name`, `qnameKey` oder `documentation.summary`).
   - Standardmäßig werden im Explorer **benannte globale Objekte** angezeigt (anonyme Inline-Typen erscheinen über ihre Eltern-Elemente im Baum/Inspektor, außer bei aktiver Volltextsuche, wenn ihre Doku/Name matcht).
   - Gruppierte Darstellung mit klaren Farb-Badges (`EL`, `CT`, `ST`, `GR`, `AG`) und Quell-Dateinamen rechtsbündig.
2. **Rechter Detail-Inspektor (`#inspector-content`):**
   - **Tab 1 – Erläuterung (`doc`):**
     - Vollständige Metadaten-Karte: Kanonischer Name, Objektart, `targetNamespace`, Quell-XSD-Datei, Kardinalität / `nillable` / `abstract` / `mixed` / `contentType`, klickbarer Link zum Zieltyp bzw. Basistyp.
     - Alle `<xs:documentation>`-Einträge (mit Sprach-Tag `de`/`en` falls vorhanden) sauber lesbar formatiert + `<xs:appinfo>`-Codeblock.
     - Bei Elementen mit ComplexType wird zusätzlich automatisch die Dokumentation des zugehörigen ComplexTypes angezeigt, falls das Element selbst keine eigene `<xs:annotation>` trägt (häufiges Muster in Praxis-XSDs!).
   - **Tab 2 – Attribute & Einschränkungen (`attrs`):**
     - Tabelle aller `effectiveAttributes`: Spalten `@Name`, `Pflicht` (`required` rot hervorgehoben, `optional` dezent), `Typ` (klickbarer Link zum SimpleType), `Default/Fixed`, `Herkunft` (eigen vs. geerbt von Basistyp/AttrGroup) und `Erläuterung`.
     - Sektion **Facets & Enumerations** (falls das Objekt ein `SimpleType` ist oder auf einen `SimpleType` / `simpleContent` zeigt): Alle Facets (`pattern`, `minLength`..`maxInclusive`) als übersichtliche Schlüssel-Wert-Chips sowie eine vollständige Tabelle aller `enumeration`-Werte inkl. deren jeweiliger `<xs:documentation>`!
   - **Tab 3 – Abhängigkeiten (`deps`):**
     - Vier übersichtliche, klickbare Sektionen:
       1. *Vererbungshierarchie:* Komplette Vorfahren-Kette (`BaseType → ...`) und direkte abgeleitete Subtypen (`Subtypes`).
       2. *Wo verwendet? (`usedBy` – Eingehende Referenzen):* Alle Elemente, Typen und Gruppen, die auf dieses Objekt verweisen (inkl. Quell-XSD).
       3. *Verwendete Typen & Gruppen (`uses` – Ausgehende Referenzen):* Alle referenzierten Kind-Typen, Attribut-Typen und Gruppen.
     - Jeder Eintrag ist ein Button mit `data-nav-id=".."` → Klick ruft `XsdApp.inspector.selectObject(id)` auf.

### 7.5 Ansicht 1: Horizontaler XSD-Strukturbaum (`#slot-5-tree-view`)

1. **Wiederverwendbarer SVG-Pan/Zoom-Controller (`svgViewport`):**
   - Mausrad zoomt relativ zur Mausposition (`scale` begrenzt auf `0.15` bis `3.0`).
   - Ziehen mit linker Maustaste auf dem Hintergrund verschiebt die Szene (`panX`, `panY`).
   - `fitToScreen()` liest `viewportGroup.getBBox()` und zentriert den Baum mit Randabstand automatisch im sichtbaren Container.
   - `exportSvg()` klont das `<svg>`, bettet die relevanten CSS-Farbwerte inline ein und lädt es per `Blob` als `.svg` herunter.
2. **Aufbau des visuellen Strukturbaums (`treeView.render`):**
   - Startknoten ist das ausgewählte Objekt (`element`, `complexType`, `simpleType` oder `group`).
   - Aus dem Objekt wird ein darstellbarer Layout-Baum (`VisualTreeNode`) abgeleitet:
     - **Element-Knoten (`width: 210, height: 54`):**
       - Durchgezogener Rahmen bei `minOccurs >= 1`, gestrichelter Rahmen (`stroke-dasharray: 5,3`) bei `minOccurs === 0`.
       - Links farbiger Balken (`--clr-el`), Titel fett (`name`), darunter Typname gekürzt (`OrderType` oder `xs:string`), rechts oben `@N`-Badge falls Attribute vorhanden sind, rechts unten Kardinalitäts-Pill (`0..*`, `1..1`) falls abweichend von `1..1`.
       - Kleines Info-Icon `ⓘ` falls `documentation.summary` existiert (zeigt Hover-Tooltip `#diagram-tooltip`).
     - **Kompositor-Knoten (`width: 68, height: 34`, abgerundetes Sechseck/Pill):**
       - Visuelle Symbole: `sequence` (`•••` mit Pfeil), `choice` (`⑂` Verzweigung, farblich hervorgehoben), `all` (`≡`).
       - Falls `minOccurs !== 1 || maxOccurs !== 1`, wird auch am Kompositor das Kardinalitäts-Badge angezeigt (z. B. wiederholbare `choice 0..*`).
     - **Auf-/Zuklappen & Rekursionsschutz:**
       - Jeder Pfad im Baum erhält einen eindeutigen `pathKey` (z. B. `"root/comp_1/el:Item"`).
       - Standardmäßig sind Wurzel + Ebene 1 aufgeklappt (`state.expandedTreePaths`).
       - Hat ein Knoten Kinder, trägt er rechts einen runden `[+]`- bzw. `[−]`-Schalter (`cx = node.x + node.w`, `cy = node.y + node.h/2`). Klick darauf toggelt `pathKey` in `state.expandedTreePaths` und rendert den Baum neu (ohne den Pan/Zoom hart zurückzusetzen).
       - **Zykluserkennung:** Taucht dieselbe `resolvedTypeId` entlang der eigenen Vorfahrenkette (`ancestorTypeIds`) erneut auf, wird sie **nicht** automatisch weiter aufgeklappt, sondern mit einem `↻ Rekursiv`-Badge markiert (kann auf expliziten Klick um jeweils eine weitere Ebene geöffnet werden).
   - **Deterministischer Baum-Layout-Algorithmus (Post-Order Y, Pre-Order X):**
     - Horizontaler Ebenenabstand `LEVEL_GAP_X = 70`, vertikaler Geschwisterabstand `SIBLING_GAP_Y = 18`.
     - Schritt 1 (Bottom-Up): Für jeden sichtbaren Knoten wird `subtreeHeight` berechnet: Blattknoten = `node.height`; Elternknoten = `Math.max(node.height, sum(child.subtreeHeight) + (n-1)*SIBLING_GAP_Y)`.
     - Schritt 2 (Top-Down): `node.x = currentX`; Kinder werden vertikal zentriert im `subtreeHeight`-Korridor platziert; Elternknoten sitzt exakt auf dem vertikalen Mittelpunkt zwischen erstem und letztem Kind (`(firstChild.centerY + lastChild.centerY) / 2`).
     - Schritt 3 (Kanten): Glatte horizontale kubische Bézier-Kurven (`M x1 y1 C mx y1, mx y2, x2 y2`) vom rechten Rand (bzw. `[−]`-Kreis) des Elternknotens zum linken Rand jedes Kindknotens.
     - Klick auf eine Element-/Typ-Box selektiert das entsprechende XSD-Objekt im rechten Inspektor (Doppelklick fokussiert dieses Objekt als neue Wurzel des Diagramms).

### 7.6 Ansicht 2: UML-ähnlicher Typ-Abhängigkeitsgraph (`#slot-6-uml-view`)

1. **Nachbarschafts-Extraktion (`depth = 1` oder `2`):**
   - Fokus ist `focusObjId` (falls ein lokales Element gewählt war, dessen `resolvedTypeId` bzw. das globale Element).
   - Aus `registry.deps` werden gesammelt:
     - **Spalte Links (Eingehend & Basis):** Direkter `baseTypeId` (oben links hervorgehoben) sowie alle `usedBy`-Quellknoten (Elemente/Typen/Gruppen, die auf das Fokus-Objekt zeigen). Bei `depth === 2` zusätzlich eine Spalte weiter links für deren Verwender/Basis (gedeckelt auf max. 25 Knoten pro Spalte mit Hinweis `"+ N weitere im Inspektor"`, damit riesige Schemata übersichtlich bleiben).
     - **Spalte Mitte:** Das fokussierte Objekt als detaillierte **UML-Kompartment-Box** (`width: 260`, variable Höhe):
       - Kopfzeile: Stereotyp `«complexType»` / `«simpleType»` / `«element»` / `«group»` + fettgedruckter Name + Quell-XSD.
       - Sektion 2 (Attribute): Bis zu 10 `effectiveAttributes` als `@name : Type [1..1]` (Rest als `+ N weitere Attribute`).
       - Sektion 3 (Struktur / Werte): Bis zu 12 direkte Kind-Elemente (`name : Type [0..*]`) bzw. bei `SimpleType` die Facets/Enum-Werte!
     - **Spalte Rechts (Ausgehend & Subtypen):** Alle abgeleiteten `subtypeIds` sowie alle `uses`-Zieltypen (`elementType`, `attributeType`, `groupRef`). Bei `depth === 2` eine weitere Spalte rechts außen.
2. **Kanten & UML-Pfeilspitzen (`<defs>` Marker):**
   - **Vererbungskante (`extends` / `restricts`):** Gestrichelte oder durchgezogene violette Linie mit **hohler Dreieckspfeilspitze** (`marker-uml-inherit`, zeigt immer vom Subtyp zum Basistyp!) und mittigem Labelpill `extends` bzw. `restricts`.
   - **Referenz-/Kompositionskante (`uses`):** Gerichtete Linie mit ausgefüllter Pfeilspitze (`marker-uml-ref`) und Labelpill (z. B. `Item [1..*]` oder `@currency`).
   - Klick auf jeden Nachbarknoten ruft `XsdApp.inspector.selectObject(nodeId)` auf und zentriert den UML-Graphen sofort auf diesen neuen Knoten!

### 7.7 Exemplarischer XML-Baukasten (`#slot-7-xml-builder`)

1. **Instanz-Erzeugung aus dem XSD (`createInstanceTree`):**
   - Wählt der Nutzer ein globales Element im Dropdown `#builder-root-select` und klickt:
     - **„Pflichtstruktur anlegen“ (`populateSamples: false`):**
       - Erzeugt den Wurzel-`InstanceNode`.
       - Alle Attribute des effektiven Typs werden in `node.attributes` angelegt: Attribute mit `use === 'required'` oder `fixedValue` sind `enabled: true` (mit `fixedValue || defaultValue || ''`); optionale Attribute sind `enabled: false` (können im Editor per Klick zugeschaltet werden).
       - Rekursive Traversierung des `effectiveCompositor` (mit Zyklusschutz: falls derselbe ComplexType bereits in `visitedTypes` liegt, wird nur bei `minOccurs >= 1` maximal 1 Ebene tief instanziiert und danach gestoppt):
         - Bei `sequence` / `all`: Für jedes Kind-Element mit `minOccurs >= 1` werden genau `minOccurs` Instanzknoten erzeugt.
         - Bei `choice`: Ist `minOccurs >= 1`, wird automatisch Zweig `0` (`choiceSelections[comp.nodeId] = 0`) vorselektiert und dessen Pflichtstruktur angelegt; ist `minOccurs === 0`, bleibt die Choice zunächst leer (`-1` = „Kein Zweig gewählt (optional)“).
     - **„Mit Musterwerten füllen“ (`populateSamples: true`):**
       - Wie oben, füllt zusätzlich alle aktiven Attribute und Blatt-Elemente über `generateSampleValue(typeDef)`:
         - Hat der Typ `facets.enumerations.length > 0` → `enumerations[0].value`.
         - Hat das Feld `fixedValue` oder `defaultValue` → diesen Wert nutzen.
         - Sonst nach `primitiveBuiltIn`: `boolean` → `"true"`, `integer`/`int`/`long`/`positiveInteger` → `"1"` (bzw. `minInclusive` falls größer), `decimal`/`double`/`float` → `"19.95"`, `date` → `"2026-01-15"`, `dateTime` → `"2026-01-15T10:30:00Z"`, `time` → `"10:30:00"`, `anyURI` → `"https://example.org/id"`, `ID` → `"ID_1"`, `string` → Beachtung von `minLength`/`maxLength` (z. B. `"Beispiel"` gekürzt/aufgefüllt) oder einfache Mustererkennung für gängige `pattern`s (`[A-Z]{2,3}` → `"DEU"`, `[0-9]{5}` → `"12345"`).
2. **Interaktiver Baukasten-Editor (`#builder-tree-editor`):**
   - Rendert eine übersichtliche, eingerückte Baum-Karten-Struktur:
     - **Knoten-Header:** Klapp-Pfeil `▾`, Element-Name `<Order>`, Typ-Info, Validierungs-Punkt (grün/rot), XSD-Kurzinfo-Tooltip sowie Aktions-Buttons rechts:
       - `[Duplizieren +]` falls das Element laut XSD mehrfach vorkommen darf (`maxOccurs === 'unbounded'` oder aktuelle Anzahl `< maxOccurs`).
       - `[↑]` `[↓]` zum Verschieben gleichnamiger Geschwisterknoten.
       - `[✕ Entfernen]` (bei Pflichtelementen mit Warnhinweis bzw. nur deaktiviert am Root-Knoten; löscht man ein Pflichtelement zu Testzwecken oder ein optionales Element, erscheint im Elternknoten sofort der Button `[+ Fehlendes/Optionales Element <Name> hinzufügen]`).
     - **Polymorphie (`xsi:type`):** Besitzt der `ComplexType` eines Elements abgeleitete Subtypen (`deps.subtypeIds.length > 0`), zeigt der Knoten ein kompaktes Dropdown *„Konkreter Typ (`xsi:type`): [Standard | SubTypeA | SubTypeB]“*, das Attribute und erlaubte Kind-Elemente dynamisch auf den gewählten Subtyp umschaltet!
     - **Attribute-Zeile (kompakt ausklappbar):**
       - Pflichtattribute (`required`) mit festem Label `@currency *`; optionale Attribute mit Checkbox `[x] @version`.
       - Eingabefeld richtet sich nach dem Attribut-SimpleType: `<select>` bei `enumeration`, `<select>` (`true`/`false`) bei `boolean`, sonst `<input type="text">` mit `placeholder` (Datentyp + Facet-Hinweis wie `Muster: [A-Z]{3}`).
     - **Wert-Eingabe (bei Blatt-Elementen / `simpleContent` / `mixed`):**
       - `<select>` bei `enumeration` (zeigt im Dropdown `WERT — Erläuterung aus xs:documentation`!), `true`/`false`-Auswahl bei `boolean`, `date`-Hinweis oder Textfeld bei sonstigen SimpleTypes. Bei `fixedValue` schreibgeschützt (`readonly`).
     - **Struktur-Steuerung für `<xs:choice>` & optionale Kind-Elemente:**
       - Enthält der ComplexType des Knotens einen `<xs:choice>`-Kompositor, rendert der Editor direkt eine hervorgehobene **Choice-Auswahlleiste** (`⑂ Auswahl (Choice): [Zweig A | Zweig B | ...]`). Wechselt der Nutzer den Zweig, werden die Kindknoten des bisherigen Zweigs sauber durch die Pflichtknoten des neu gewählten Zweigs ersetzt!
       - Für alle laut XSD erlaubten, aktuell noch hinzufügbaren Kind-Elemente (`count < maxOccurs`) zeigt der Knoten unten eine Aktionsleiste **`+ Kind-Element hinzufügen:`** mit Chips für jedes verfügbare Kind-Element inkl. Kardinalitäts-Anzeige (`+ DeliveryNotes (0..1)`, `+ LineItem (1..*)`).

### 7.8 XML-Import, XSD-Validierungs-Engine & XML-/SVG-Ausgabe (`#slot-8-xml-io-validator`)

1. **Import bestehender XML-Dateien & Hydrierung in den Baukasten (`importXmlText`):**
   - Parst `xmlText` mit `DOMParser`. Bei Syntaxfehlern Rückgabe von `parseError` (Anzeige in `#xml-import-error`).
   - Ermittelt für das XML-Wurzelelement `{rootEl.namespaceURI || ''}rootEl.localName` und sucht das passende globale Element in `registry.elementsByQName` (Fallback: falls die XML-Datei keinen Namespace deklariert hat, aber genau ein globales Element gleichen `localName`s im Schema existiert, wird dieses zugeordnet und eine Validierungswarnung wegen fehlendem `xmlns` vermerkt).
   - **Rekursive Hydrierung (`hydrateDomElement(domEl, expectedSchemaEl)`):**
     - Legt einen `InstanceNode` an. Wurde `expectedSchemaEl` nicht im Schema gefunden, wird `isUnknown = true` gesetzt, aber der Knoten samt allen seinen XML-Attributen, seinem Text und seinen XML-Kindern vollständig übernommen (nichts geht verloren!).
     - Prüft `xsi:type` am `domEl`: Falls gesetzt, wird der QName aufgelöst und `xsiTypeOverride` gesetzt.
     - Gleiche alle erwarteten `effectiveAttributes` mit `domEl.attributes` ab (`xmlns`- und `xsi:`-Steuerattribute werden übersprungen). Im XML vorhandene Attribute werden `enabled: true` mit ihrem gelesenen Wert gesetzt; im XML vorhandene, aber laut XSD unbekannte Attribute werden mit `isUnknown: true, enabled: true` angehängt.
     - Liest direkten Textinhalt (nur `Node.TEXT_NODE` / `Node.CDATA_SECTION_NODE` zusammengesetzt und bei nicht-reinem Whitespace übernommen).
     - Für jedes Kind-XML-Element in `domEl.children`: Sucht im `effectiveCompositor` des Eltern-ComplexTypes nach einer passenden `ElementDef` (Abgleich nach `(localName, namespace)` bzw. Fallback `localName`). Wird das Kind innerhalb eines `<xs:choice>`-Kompositors gefunden, wird automatisch `choiceSelections[choiceNode.nodeId]` auf den entsprechenden Zweig-Index gesetzt! Unbekannte Kind-Elemente werden mit `isUnknown: true` aufgenommen.
   - Nach erfolgreichem Import wird `state.xmlInstance = hydratedRoot` gesetzt, in den Tab `#tab-main-builder` gewechselt, sofort validiert und sowohl im Baum-Editor als auch im XML-/SVG-Preview dargestellt!

2. **Regelbasierte XSD-Validierungs-Engine (`validateInstance`):**
   - Durchläuft `state.xmlInstance` rekursiv und sammelt `ValidationIssue[]`:
     1. **Unbekannte Elemente & Attribute:** `node.isUnknown === true` → `UNKNOWN_ELEMENT`; `attr.isUnknown === true && !complexType.hasAnyAttribute` → `UNKNOWN_ATTRIBUTE`.
     2. **Pflichtattribute & Attribut-Facets:** `schemaAttr.use === 'required'` und (`!attr.enabled` oder leerer Wert ohne erlaubten Leerstring) → `ATTR_REQUIRED`; `fixedValue` verletzt → `ATTR_FIXED`; Wertprüfung gegen den `SimpleType` des Attributs.
     3. **Kompositor-, Reihenfolge- & Kardinalitätsprüfung (`validateCompositor`):**
        - Prüft für jedes `ElementDef` in `sequence` / `all`, ob die tatsächliche Anzahl passender Kind-Knoten zwischen `minOccurs` und `maxOccurs` liegt (`MISSING_REQUIRED` bzw. `MAX_OCCURS`).
        - Prüft in `sequence`, ob die vorhandenen Kind-Elemente in der definierten Reihenfolge auftreten (`SEQUENCE_ORDER`).
        - Prüft in `choice`, ob bei `minOccurs >= 1` mindestens ein Zweig belegt ist (`CHOICE_EMPTY`) und ob gleichzeitig Elemente aus **mehreren** sich ausschließenden Zweigen einer einfachen `choice` (`maxOccurs === 1`) existieren (`CHOICE_CONFLICT`, z. B. aus einer fehlerhaft importierten XML-Datei!).
     4. **Datentyp- & SimpleType-Facet-Prüfung (`validateSimpleValue`):**
        - Ist `nillable === true` und kein Wert gesetzt, ist leer erlaubt; sonst Prüfung gegen `fixedValue`, Basis-Datentyp (`integer` via `/^[+-]?\d+$/`, `decimal` via `/^[+-]?(\d+(\.\d+)?|\.\d+)$/`, `boolean` in `['true','false','1','0']`, `date` via `/^\d{4}-\d{2}-\d{2}/`, `dateTime` via ISO-8601-Regex) sowie alle `facets`:
          - `enumerations`: Wert muss in `enumerations.map(e => e.value)` liegen (`FACET_ENUM`).
          - `patterns`: Jedes XSD-Pattern `p` wird als vollständig verankerter Ausdruck `new RegExp('^(?:' + p + ')$', 'u')` geprüft (`FACET_PATTERN`, mit `try/catch` falls ein exotisches XSD-Regex-Konstrukt in JS nicht kompiliert).
          - `exactLength`, `minLength`, `maxLength` (`FACET_LENGTH`).
          - `minInclusive`, `maxInclusive`, `minExclusive`, `maxExclusive` (numerischer Vergleich bei Zahlentypen) sowie `totalDigits` / `fractionDigits` (`FACET_RANGE`).

3. **Sauberer XML-Serializer (`serializeToXml`):**
   - Sammelt alle im `InstanceNode`-Baum tatsächlich verwendeten Namespaces (`root.namespace`, qualifizierte Kind-Elemente, qualifizierte Attribute, `xsi` falls `xsiTypeOverride` genutzt wird) und vergibt sprechende Präfixe aus `registry.namespaces` (bzw. `ns1`, `ns2` als Fallback; der Namespace des Root-Elements kann sauber als `xmlns="..."` oder mit seinem Schema-Präfix ausgegeben werden).
   - Erzeugt eine XML-Deklaration `<?xml version="1.0" encoding="UTF-8"?>` und rückt jede Ebene sauber mit 2 Leerzeichen ein.
   - Ist `options.includeComments === true` und besitzt ein Element eine `documentation.summary`, wird über dem öffnenden Tag ein einzeiliger Kommentar `<!-- ... -->` eingefügt (`--` im Text sicher durch `- -` ersetzt).

4. **Grafischer XML-Instanzbaum (`renderInstanceSvg` in `#builder-instance-svg`):**
   - Nutzt denselben Layout-Ansatz wie der Strukturbaum, visualisiert aber die **konkreten Instanzdaten** des Nutzers:
     - Jede Box zeigt `<ElementName>`, darunter aktive `@attr="wert"`-Paare und bei Blattknoten den konkreten Wert `"EUR"` / `"19.95"` hervorgehoben.
     - Hat ein Knoten einen Eintrag in `state.validationIssues`, erhält die Box im SVG einen roten Rahmen und ein `!`-Fehler-Badge!
     - Klick auf einen Knoten im Instanz-SVG fokussiert sofort das zugehörige Eingabefeld links im `#builder-tree-editor`.
