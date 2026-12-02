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

### 6.1 `XsdApp.utils` & `XsdApp.loader` (`#slot-1-core`)
```javascript
XsdApp.utils = {
  uid(prefix = 'id'): string,
  escapeHtml(str): string,
  escapeXml(str): string,
  makeQNameKey(ns, localName): string,
  parseQNameKey(qnameKey): { namespace: string, localName: string },
  resolveQNameOnNode(xmlElement, rawQName, defaultNs = ''): string,
  getXsChildren(parentEl, localNameFilter = null): Element[],
  getFirstXsChild(parentEl, localName): Element | null,
  formatCardinality(minOccurs, maxOccurs): string,
  downloadTextFile(fileName, content, mimeType = 'application/xml'): void
};

XsdApp.loader = {
  initDragAndDrop(): void,
  loadFileList(fileList): Promise<void>,
  addXsdText(fileName, xmlText, rawPath = fileName): void,
  removeFile(fileName): void,
  clearAll(): void,
  rebuildAll(): void,
  loadDemoSchemas(): void
};
```

### 6.2 `XsdApp.parser` (`#slot-2-parser`) & `XsdApp.resolver` (`#slot-3-resolver`)
```javascript
XsdApp.parser = {
  parseXsdDocument(fileName, xmlText): { parsedSchema: ParsedSchema | null, error: string | null },
  parseAnnotation(xsEl): AnnotationDoc
};

XsdApp.resolver = {
  buildRegistry(filesMap): SchemaRegistry,
  getObject(objId): ObjectDef | null,
  findGlobalElements(): ElementDef[],
  getEffectiveObjectModel(objId): { obj, targetType, builtInTypeName, compositor, attributes, facets }
};
```

### 6.3 UI-, Diagramm- & XML-Module (`#slot-4` bis `#slot-9`)
```javascript
XsdApp.inspector = { init(), selectObject(objId, options), goBack(), goForward(), renderExplorer(), renderBreadcrumbs(), renderInspector() };
XsdApp.svgViewport = { mainCtrl: null, createController(svgEl, viewportGroupId) };
XsdApp.treeView = { init(), render(rootObjId), expandAll(maxDepth = 3), collapseAll() };
XsdApp.umlView = { init(), render(focusObjId, depth = 1) };
XsdApp.builder = { init(), populateRootSelect(), startFromObject(objId, withSampleValues), createInstanceTree(elementDef, options), generateSampleValue(typeIdOrObj, schemaElOrAttr), renderEditor(), focusInstanceNode(uid) };
XsdApp.xmlIO = { init(), serializeToXml(rootInstance, options), validateInstance(rootInstance), importXmlText(xmlText), renderPreviewAndValidation(), renderInstanceSvg(rootInstance) };
XsdApp.app = { init(), switchMainTab(tabName), renderWarningsBanner(), renderFilesModal(), runSelfCheck() };
```
