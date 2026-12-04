# Schritt-für-Schritt Build-Playbook für `gemma4:31b` (Open WebUI Copy & Paste)

Dieses Dokument enthält **10 vollständig selbstständige Copy-&-Paste-Prompts**, mit denen `gemma4:31b` in einem reinen Chat-Interface (z. B. Open WebUI) die komplette Single-File-HTML-App `index.html` von Grund auf erzeugt.

---

## 0. Wichtige Vorbereitung in Open WebUI (vor Phase 1 lesen!)

### Empfohlene Modell-Parameter für `gemma4:31b`
Öffne in Open WebUI rechts oben die **Chat-Steuerung (Controls / Advanced Params)** und setze folgende Werte, damit Code weder kreativ umbenannt noch mitten in der Ausgabe abgeschnitten wird:

- **`Temperature`**: `0.15` *(sorgt für deterministischen Code und exakte Einhaltung aller IDs)*
- **`Max Tokens` (`num_predict`)**: `8192` *(wichtig: der Standardwert `2048` in manchen Ollama-Setups schneidet Antworten nach ~150 Zeilen ab!)*
- **`Context Length` (`num_ctx`)**: `16384` (oder `32768`, falls alle Prompts im selben Chat laufen)

### Tipp: Frischer Chat pro Phase ist jederzeit möglich!
Jeder der 10 Prompts unten enthält **alle exakt benötigten `window.XsdApp`-Signaturen und DOM-IDs** direkt im Prompt-Text.
- **Vorteil:** Du musst nicht zwingend alle 10 Schritte in einem einzigen riesigen Chat ausführen. Wenn die Antwortgeschwindigkeit ab Phase 5 langsamer wird, öffne einfach einen **neuen leeren Chat** – das Modell hat trotzdem alle Schnittstellen sofort parat!
- Optional kannst du `00_ARCHITEKTUR_UND_SPEZIFIKATION.md` in Open WebUI als Dokument/Knowledge anhängen, es ist dank der selbstständigen Prompts aber nicht einmal zwingend nötig.

### System-Prompt für Open WebUI (einmalig eintragen)
````text
Du bist ein präziser Senior Frontend- & XML/XSD-Architekt. Du baust schrittweise Module für eine 100% offlinefähige Single-File-HTML-App (Vanilla JavaScript ES2022, HTML5, CSS3, natives SVG, DOMParser).
Strikte Regeln:
1. Keine externen Bibliotheken, keine CDN-Links, kein fetch() ins Internet.
2. Halte dich exakt an alle vorgegebenen DOM-IDs, Funktionsnamen und Objektstrukturen auf window.XsdApp.
3. Schreibe vollständigen, lauffähigen Code ohne Auslassungen ("// TODO", "// ...", "/* restlicher Code */" sind strikt verboten).
4. Gib ausschließlich den angeforderten Codeblock aus, ohne lange Vorrede oder Nachbemerkung.
````

### Notfall-Prompt, falls eine Antwort doch einmal am Ende abgeschnitten wird
Sollte Open WebUI mitten in einer Funktion stoppen, sende im selben Chat einfach diesen Dreizeiler:
````text
Deine Ausgabe wurde am Token-Limit abgeschnitten. Setze den Code exakt ab der letzten vollständigen Zeile nahtlos in einem neuen Codeblock fort (wiederhole nur die letzte vollständige Zeile zur Orientierung, keinen Code davor). Keine Platzhalter!
````

---

## Phase 1: HTML5-Grundgerüst, CSS-Design-System & Slot-Anker (`index.html` anlegen)

- **Aktion:** Kopiere den folgenden Prompt in Open WebUI. Speichere den ausgegebenen HTML-Code als neue Datei **`index.html`**.
- **Prüfung nach dem Speichern:** Öffne `index.html` per Doppelklick im Browser. Du siehst sofort das komplette 3-Spalten-Interface im Dark-Mode (Header, linke Explorer-Spalte, mittlere Bühne, rechter Inspektor, Fußleiste) ohne Fehler in der Browser-Konsole (`F12`).

````text
Erstelle das vollständige HTML5- und CSS3-Grundgerüst der Offline-Single-File-App "XSD Visualizer & XML Studio" als komplette Datei `index.html`.
WICHTIG: Implementiere noch KEINE Fachlogik für Parser oder Diagramme, sondern lege am Ende von `<body>` exakt `#slot-0-init` sowie die 9 leeren `<script>`-Container an, in die in den nächsten Schritten die Module eingefügt werden.

Anforderungen an HTML & exakt einzuhaltende DOM-IDs:
1. `<html lang="de" data-theme="dark">` mit `<style id="app-styles">`.
2. Modernes, kompaktes 3-Spalten-IDE-Layout (`height: 100vh; overflow: hidden; display: grid; grid-template-rows: auto auto 1fr auto;`) mit CSS-Variablen für `html[data-theme="dark"]` und `html[data-theme="light"]` sowie Farbcodes für Objektarten (`--clr-el: #3b82f6`, `--clr-ct: #8b5cf6`, `--clr-st: #10b981`, `--clr-gr: #f59e0b`, `--clr-at: #06b6d4`, `--clr-err: #ef4444`, `--clr-warn: #f59e0b`).
3. Oberer Header:
   - App-Titel, `#btn-upload-xsd`, verstecktes `<input type="file" id="input-xsd-files" multiple accept=".xsd,.xml">`, `#btn-upload-folder`, verstecktes `<input type="file" id="input-xsd-folder" webkitdirectory directory multiple>`, `#btn-load-demo`, `#btn-manage-files`, `#btn-clear-all`, `#btn-theme-toggle`.
   - Navigationsleiste darunter/integriert: `#nav-btn-back`, `#nav-btn-forward`, `#nav-breadcrumbs`.
4. Einklappbares Warnbanner `#banner-warnings` (standardmäßig `hidden`).
5. Hauptbereich (3 Spalten: Links `290px`, Mitte `1fr`, Rechts `360px`, jeweils unabhängig scrollbar):
   - Linke Sidebar (Explorer): `#explorer-search` (`type="search"`), `#explorer-ns-select` (`<select>`), `#explorer-type-filters` mit 5 Filter-Buttons (`data-filter="all"`, `"element"`, `"complexType"`, `"simpleType"`, `"group"`), `#explorer-stats`, `#explorer-list`.
   - Mittlere Bühne:
     - Haupt-Tabs: `#tab-main-tree` (`data-main-tab="tree"`), `#tab-main-uml` (`data-main-tab="uml"`), `#tab-main-builder` (`data-main-tab="builder"`).
     - Sektion `#panel-main-diagram`:
       - Toolbar `#diagram-toolbar` mit `#btn-zoom-in`, `#btn-zoom-out`, `#btn-zoom-fit`, `#btn-expand-all`, `#btn-collapse-all`, `<select id="uml-depth-select"><option value="1">1 Hop</option><option value="2">2 Hops</option></select>`, `#btn-export-svg`, `#btn-start-xml-from-selected`.
       - `#diagram-svg-container` (`position: relative; flex: 1; overflow: hidden;`) mit `<svg id="diagram-svg" width="100%" height="100%"><defs></defs><g id="diagram-viewport"></g></svg>`, zentriertem `#diagram-empty-state` (mit Hinweis auf XSD-Upload oder Demo) und absolut positioniertem `#diagram-tooltip` (`hidden`).
     - Sektion `#panel-main-builder` (`hidden` im Startzustand):
       - Obere Baukasten-Leiste: `<select id="builder-root-select"></select>`, `#btn-builder-init-required`, `#btn-builder-generate-sample`, `#btn-builder-import-xml`, `#btn-builder-validate`, Label mit `<input type="checkbox" id="chk-builder-comments">`, `#builder-view-modes` (3 Buttons mit `data-builder-view="split"`, `"visual"`, `"code"`), `#btn-copy-xml`, `#btn-download-xml`.
       - Split-Bereich (CSS Grid 1fr 1fr, umschaltbar per Klasse `view-split`, `view-visual`, `view-code`):
         - Links `#builder-tree-editor` (scrollbar)
         - Rechts `#builder-preview-pane` mit `#builder-xml-code-wrap` (`<pre><code id="builder-xml-output"></code></pre>`) und `#builder-visual-svg-wrap` (`<svg id="builder-instance-svg" width="100%" height="100%"><g id="instance-svg-viewport"></g></svg>`).
       - Unten im Baukasten `#builder-validation-drawer` mit `#validation-summary-badge` und `#validation-issues-list`.
   - Rechte Sidebar (Detail-Inspektor):
     - `#inspector-header`
     - Tabs `#tab-insp-doc` (`data-insp-tab="doc"`), `#tab-insp-attrs` (`data-insp-tab="attrs"`), `#tab-insp-deps` (`data-insp-tab="deps"`).
     - `#inspector-content` (scrollbar).
6. Untere Statusleiste mit `#status-files-count`, `#status-objects-count`, `#status-validation-state`, `#status-message`.
7. Overlays & Modals (alle standardmäßig mit Attribut `hidden` und sauberem Modal-Backdrop-Styling):
   - `#dropzone-overlay` (Vollbild-Hinweis beim Hineinziehen von `.xsd`/`.xml`-Dateien)
   - `#modal-files` mit Tabelle `<table><tbody id="files-table-body"></tbody></table>`, `#missing-imports-list`, `#btn-modal-files-add`, `#btn-modal-files-close`
   - `#modal-xml-import` mit `<input type="file" id="input-xml-file" accept=".xml">`, `<textarea id="textarea-xml-import" rows="12"></textarea>`, `#xml-import-error`, `#btn-confirm-xml-import`, `#btn-cancel-xml-import`.
8. Exakt diese `<script>`-Blöcke am Ende von `<body>`:
   - `<script id="slot-0-init">`: Initialisiert `window.XsdApp` mit:
     `constants: { XS_NS: 'http://www.w3.org/2001/XMLSchema', XSI_NS: 'http://www.w3.org/2001/XMLSchema-instance', XML_NS: 'http://www.w3.org/XML/1998/namespace' }`,
     `state: { files: new Map(), registry: null, selectedId: null, history: [], historyIndex: -1, activeMainTab: 'tree', activeInspectorTab: 'doc', activeBuilderView: 'split', searchQuery: '', explorerFilter: 'all', namespaceFilter: 'all', expandedTreePaths: new Set(), umlDepth: 1, xmlInstance: null, selectedInstanceUid: null, validationIssues: [], includeDocComments: false }`,
     `bus: { _listeners: {}, on(e, fn){...}, emit(e, p){...} }`,
     sowie leeren Objekten `utils: {}, loader: {}, parser: {}, resolver: {}, inspector: {}, svgViewport: {}, treeView: {}, umlView: {}, builder: {}, xmlIO: {}, app: {}`.
   - Danach exakt diese 9 leeren Script-Tags (jeweils mit dem Kommentar darin):
     `<script id="slot-1-core">/* [PASTE_SLOT_1_CORE] */</script>`
     `<script id="slot-2-parser">/* [PASTE_SLOT_2_PARSER] */</script>`
     `<script id="slot-3-resolver">/* [PASTE_SLOT_3_RESOLVER] */</script>`
     `<script id="slot-4-inspector">/* [PASTE_SLOT_4_INSPECTOR] */</script>`
     `<script id="slot-5-tree-view">/* [PASTE_SLOT_5_TREE_VIEW] */</script>`
     `<script id="slot-6-uml-view">/* [PASTE_SLOT_6_UML_VIEW] */</script>`
     `<script id="slot-7-xml-builder">/* [PASTE_SLOT_7_XML_BUILDER] */</script>`
     `<script id="slot-8-xml-io-validator">/* [PASTE_SLOT_8_XML_IO_VALIDATOR] */</script>`
     `<script id="slot-9-bootstrap">/* [PASTE_SLOT_9_BOOTSTRAP] */</script>`

Gib die vollständige Datei `index.html` ohne Platzhalter im CSS oder HTML aus.
````

---

## Phase 2: Kern-Utilities, Multi-File-Loader, Drag & Drop & Demo-XSDs (`#slot-1-core`)

- **Aktion:** Kopiere den JavaScript-Inhalt der Antwort in `index.html` zwischen `<script id="slot-1-core">` und `</script>` (ersetze `/* [PASTE_SLOT_1_CORE] */`).
- **Prüfung im Browser:** Öffne die Konsole (`F12`) und tippe `typeof XsdApp.loader.loadDemoSchemas` → muss `"function"` ausgeben.

````text
Implementiere das Modul für `<script id="slot-1-core">` als IIFE `(function(XsdApp) { 'use strict'; ... })(window.XsdApp);`.
Gib NUR den reinen JavaScript-Code aus (ohne umschließende `<script>`-Tags), bereit zum Einfügen in `#slot-1-core`.

Vorhandener globaler Vertrag auf `window.XsdApp`:
- `XsdApp.constants = { XS_NS: 'http://www.w3.org/2001/XMLSchema', XSI_NS: 'http://www.w3.org/2001/XMLSchema-instance', XML_NS: 'http://www.w3.org/XML/1998/namespace' }`
- `XsdApp.state.files` (`Map<fileName, XsdFileEntry>`)
- `XsdApp.bus.emit(event, payload)`

1. Implementiere `XsdApp.utils` vollständig mit exakt diesen Methoden:
   - `uid(prefix = 'id')`: fortlaufender Zähler `"id_1"`, `"id_2"`, ...
   - `escapeHtml(str)` und `escapeXml(str)`: sicheres Maskieren von `&`, `<`, `>`, `"`, `'`.
   - `makeQNameKey(ns, localName)`: gibt `'{' + (ns || '') + '}' + localName` zurück.
   - `parseQNameKey(qnameKey)`: zerlegt `"{ns}local"` in `{ namespace, localName }` (falls kein `{...}`, `{ namespace: '', localName: qnameKey }`).
   - `resolveQNameOnNode(xmlElement, rawQName, fallbackNs = '')`:
     - Falls `!rawQName`, gib `''` zurück.
     - Falls `rawQName.includes(':')`: teile in `[prefix, local]`, bestimme `ns = (prefix === 'xml' ? XML_NS : xmlElement.lookupNamespaceURI(prefix)) || ''`, gib `makeQNameKey(ns, local)` zurück.
     - Falls kein Doppelpunkt: bestimme `ns = xmlElement.lookupNamespaceURI(null) || fallbackNs || ''`, gib `makeQNameKey(ns, rawQName.trim())` zurück.
   - `getXsChildren(parentEl, localNameFilter = null)`: liefert Array aller direkten `parentEl.children`, deren `namespaceURI === XS_NS` ist. Falls `localNameFilter` ein String ist, filtere auf `el.localName === localNameFilter`; falls ein Array, auf `localNameFilter.includes(el.localName)`.
   - `getFirstXsChild(parentEl, localName)`: erstes passendes Kind oder `null`.
   - `formatCardinality(minOccurs, maxOccurs)`: gibt z. B. `"1..1"`, `"0..1"`, `"0..*"` (für `'unbounded'`), `"1..*"` zurück.
   - `downloadTextFile(fileName, content, mimeType = 'application/xml')`: erzeugt `Blob`, temporären `<a>`-Link, klickt ihn und räumt `URL.revokeObjectURL` auf.

2. Implementiere `XsdApp.loader` vollständig mit exakt diesen Methoden:
   - `addXsdText(fileName, xmlText, rawPath = fileName)`:
     Normalisiert `cleanName = fileName.split(/[\\/]/).pop()`. Speichert in `XsdApp.state.files.set(cleanName, { fileName: cleanName, rawPath, xmlText, sizeBytes: new Blob([xmlText]).size, parseError: null, parsedSchema: null })`.
   - `loadFileList(fileList, options = { fromFolder: false })` (`async`):
     Akzeptiert `FileList`, `File[]` oder `{ file, relPath }[]`. Überspringt bei Ordner-Scans (`fromFolder: true`) oder gemischten Drops automatisch alle Dateien ohne `.xsd`/`.xml`-Endung (zählt `ignoredCount`). Prüft für `.xsd`/`.xml`-Dateien per `DOMParser`, ob das Wurzelelement `localName === 'schema' && namespaceURI === XS_NS` ist oder der Dateiname auf `.xsd` endet:
     - Falls XSD: ruft `addXsdText(file.name, text, relPath || file.webkitRelativePath || file.name)` auf (bewahrt bei gleichnamigen Dateien in verschiedenen Unterordnern den relativen Pfad als Schlüssel).
     - Falls XML-Instanzdatei (nicht `xs:schema`): nur bei `!fromFolder` in den XML-Baukasten importieren (bei Ordner-Scans werden fremde `.xml`-Dateien sauber ignoriert).
     Ruft nach dem Einlesen von XSDs `rebuildAll()` auf und sendet `XsdApp.bus.emit('status:notify', ...)` inkl. Anzahl geladener XSDs und ignorierter Dateien.
   - `collectDroppedFiles(dataTransfer)` (`async`):
     Nutzt `dataTransfer.items` + `item.webkitGetAsEntry()` und traversiert Ordner rekursiv über `entry.createReader().readEntries()` in einer Schleife bis ein leerer Batch zurückkommt (wichtig für Ordner mit >100 Dateien; ignoriert `.git`/`node_modules`), gibt `{ items: [{ file, relPath }], fromFolder: boolean }` zurück.
   - `initDragAndDrop()`:
     Bindet `dragenter`, `dragover`, `dragleave`, `drop` auf `window` mit Zähler gegen Child-Flackern, blendet `#dropzone-overlay` ein/aus und übergibt das Ergebnis von `await collectDroppedFiles(e.dataTransfer)` an `loadFileList(items, { fromFolder })`.
   - `removeFile(fileName)`: löscht aus `state.files` und ruft `rebuildAll()`.
   - `clearAll()`: leert `state.files`, setzt `state.registry = null`, `state.selectedId = null`, `state.history = []`, `state.historyIndex = -1`, `state.xmlInstance = null`, `state.validationIssues = []`, emittiert `'schemas:changed'` mit `null` und `'instance:changed'`.
   - `rebuildAll()`:
     Iteriert über `state.files`. Falls `XsdApp.parser.parseXsdDocument` verfügbar ist, parst jede Datei und speichert `parseError` und `parsedSchema`.
     Falls `XsdApp.resolver.buildRegistry` verfügbar ist, setzt `state.registry = XsdApp.resolver.buildRegistry(state.files)`.
     Emittiert `XsdApp.bus.emit('schemas:changed', state.registry)`.
     Falls `state.selectedId` leer oder nicht mehr in `state.registry?.objectsById` vorhanden ist, wählt automatisch das erste globale Element (oder erste Objekt) über `XsdApp.inspector?.selectObject?.(firstId)`.
   - `initDragAndDrop()`:
     Bindet `dragenter`, `dragover`, `dragleave`, `drop` auf `window` mit Zähler gegen Child-Flackern, blendet `#dropzone-overlay` ein/aus und übergibt gedroppte Dateien an `loadFileList(e.dataTransfer.files)`.
   - `loadDemoSchemas()`:
     Lädt zwei reichhaltige, realistische In-Memory-XSD-Dateien (`common.xsd` mit `targetNamespace="urn:demo:common"` inkl. `CurrencyCodeType` mit Enumerations `EUR`/`USD`/`GBP` + Dokumentation, `ZipCodeType` mit Pattern `[0-9]{5}`, `AddressType`, `AuditAttrGroup`; sowie `order.xsd` mit `targetNamespace="urn:demo:order"` und `<xs:import namespace="urn:demo:common" schemaLocation="common.xsd"/>`, globalem Root-Element `Order`, `OrderType`, `ExpressOrderType` als `extension` von `OrderType`, `<xs:choice>` für Zahlungsart `Invoice` vs. `CardPayment`, sowie `LineItem` mit `maxOccurs="unbounded"` und Pflichtattribut `@currency`), und ruft `rebuildAll()` auf.

Keine Platzhalter oder TODOs!
````

---

## Phase 3: Präfix-agnostischer XSD-DOM-Parser (`#slot-2-parser`)

- **Aktion:** Kopiere den ausgegebenen JS-Code in `index.html` in `<script id="slot-2-parser">` (ersetze `/* [PASTE_SLOT_2_PARSER] */`).
- **Prüfung im Browser:** In der Konsole (`F12`): `XsdApp.loader.loadDemoSchemas(); console.log(XsdApp.state.files.get('order.xsd').parsedSchema)` → zeigt das fertig geparste Schema-Objekt mit `elements`, `complexTypes`, `imports`!

````text
Implementiere das Modul für `<script id="slot-2-parser">` als IIFE `(function(XsdApp) { 'use strict'; ... })(window.XsdApp);`.
Gib NUR den reinen JavaScript-Code aus (ohne `<script>`-Tags).

Nutze `XsdApp.constants.XS_NS` und die Helfer aus `XsdApp.utils` (`uid`, `makeQNameKey`, `resolveQNameOnNode`, `getXsChildren`, `getFirstXsChild`).
WICHTIG: Prüfe XSD-Tags NIEMALS über `tagName` mit festem Präfix `xs:`, sondern immer über `el.namespaceURI === XS_NS` und `el.localName`!

Implementiere `XsdApp.parser = { parseXsdDocument(fileName, xmlText), parseAnnotation(xsEl) }` exakt gemäß diesem Datenvertrag:

1. `parseAnnotation(xsEl)`:
   Sucht direktes `<annotation>`-Kind von `xsEl`. Sammelt alle `<documentation>`-Kinder als `{ lang: docEl.getAttribute('xml:lang') || docEl.getAttribute('lang') || '', text: docEl.textContent.trim() }` und alle `<appinfo>`-Kinder als getrimmte Strings.
   Gibt `{ docs, appinfos, summary: docs.find(d => d.text)?.text || '' }` zurück.

2. `parseXsdDocument(fileName, xmlText)`:
   - Parst mit `new DOMParser().parseFromString(xmlText, 'application/xml')`.
   - Prüft auf `<parsererror>` (`doc.querySelector('parsererror') || doc.getElementsByTagName('parsererror')[0]`). Falls vorhanden: gib `{ parsedSchema: null, error: errEl.textContent.trim() }` zurück.
   - Prüft `root = doc.documentElement`: muss `root.namespaceURI === XS_NS && root.localName === 'schema'` sein, sonst Fehlermeldung zurückgeben.
   - Liest `targetNamespace = root.getAttribute('targetNamespace') || ''`, `elementFormDefault = root.getAttribute('elementFormDefault') || 'unqualified'`, `attributeFormDefault = root.getAttribute('attributeFormDefault') || 'unqualified'`.
   - Liest alle `xmlns` / `xmlns:*` Attribute auf `root` in `nsPrefixes` (`{ prefix: uri }`, Default-NS unter Schlüssel `''`).
   - Parst alle direkten `<import>` und `<include>` Kinder in `imports: [{ kind: 'import'|'include', namespace: kind === 'include' ? targetNamespace : (el.getAttribute('namespace') || ''), schemaLocation: el.getAttribute('schemaLocation') || '' }]`.

3. Vollständige Extraktion aller XSD-Strukturen innerhalb von `parseXsdDocument`:
   Halte Listen `elements = []`, `complexTypes = []`, `simpleTypes = []`, `groups = []`, `attributeGroups = []`, `attributes = []`.
   WICHTIG für anonyme Inline-Typen: Wenn ein `<element>` oder `<attribute>` ein direktes Kind `<complexType>` oder `<simpleType>` besitzt, parse diesen Typ über dieselbe Funktion mit `isAnonymous: true` und einer eindeutigen synthetischen Namen/ID (z. B. `ct:${makeQNameKey(targetNamespace, parentPath + '$anon_' + anonCounter++)}`), füge ihn ebenfalls zu `complexTypes` bzw. `simpleTypes` hinzu und setze am Element/Attribut direkt `isAnonymousType: true` sowie `resolvedTypeId: anonType.id` und `typeRef: anonType.qnameKey`!

   Exakte Objektstrukturen:
   - `ElementDef`:
     `{ id, kind: 'element', isGlobal, isAnonymousType, name, namespace, qnameKey, sourceFile: fileName, typeRef, resolvedTypeId, refTarget, substitutionGroup, minOccurs, maxOccurs, defaultValue, fixedValue, nillable, abstract, documentation }`
     - Globale Elemente haben `id = 'el:' + makeQNameKey(targetNamespace, name)`.
     - Lokale Elemente haben `id = 'le:' + makeQNameKey(targetNamespace, parentPath + '/' + (name || refRaw) + '_' + localIdx)`.
     - Falls `ref="..."` gesetzt ist: `refTarget = resolveQNameOnNode(el, refRaw, targetNamespace)`.
     - Lokaler Namespace (wenn kein `ref`): falls `el.getAttribute('form') === 'qualified'` oder (`!el.hasAttribute('form') && elementFormDefault === 'qualified'`), dann `targetNamespace`, sonst `''`.
     - `minOccurs = parseInt(el.getAttribute('minOccurs') ?? '1', 10)`, `maxOccurs = el.getAttribute('maxOccurs') === 'unbounded' ? 'unbounded' : parseInt(el.getAttribute('maxOccurs') ?? '1', 10)`.
   - `CompositorNode` (`parseCompositor(compEl, parentPath)` für `sequence`, `choice`, `all`):
     `{ nodeId: uid('comp'), compositor: compEl.localName, minOccurs, maxOccurs, documentation: parseAnnotation(compEl), items: [...] }`
     Iteriere in Dokumentreihenfolge über direkte XS-Kinder von `compEl`:
     - `element` -> `{ itemKind: 'element', element: parseElement(child, false, parentPath) }`
     - `sequence` | `choice` | `all` -> `{ itemKind: 'compositor', compositorNode: parseCompositor(child, parentPath) }`
     - `group` (mit `ref`) -> `{ itemKind: 'groupRef', refQName: resolveQNameOnNode(child, child.getAttribute('ref'), targetNamespace), minOccurs, maxOccurs }`
     - `any` -> `{ itemKind: 'any', namespaceConstraint: child.getAttribute('namespace') || '##any', processContents: child.getAttribute('processContents') || 'strict', minOccurs, maxOccurs }`
   - `AttributeDef` (`parseAttribute(attrEl, isGlobal, parentPath)`):
     `{ id: isGlobal ? 'at:' + qnameKey : uid('attr'), kind: 'attribute', isGlobal, name, namespace, qnameKey, sourceFile: fileName, refTarget, typeRef, resolvedTypeId, use: attrEl.getAttribute('use') || 'optional', defaultValue: attrEl.getAttribute('default'), fixedValue: attrEl.getAttribute('fixed'), inheritedFrom: null, documentation: parseAnnotation(attrEl) }`.
   - `ComplexTypeDef` (`parseComplexType(ctEl, isAnonymous, syntheticName)`):
     Unterstütze ALLE 3 XSD-Varianten:
     a) Direkte Kinder (`sequence` | `choice` | `all` | `group` + `attribute` + `attributeGroup` + `anyAttribute`). Falls direktes Kind `<group ref="...">` ist, verpacke es in einen `sequence`-Compositor mit einem `groupRef`-Item.
     b) `<complexContent>` mit `<extension base="...">` oder `<restriction base="...">`: setze `derivationMethod = 'extension'|'restriction'`, `baseTypeQName = resolveQNameOnNode(derEl, derEl.getAttribute('base'), targetNamespace)`, parse dortigen Compositor sowie Attribute/AttributeGroups.
     c) `<simpleContent>` mit `<extension base="...">` oder `<restriction base="...">`: setze `contentType = 'simpleContent'`, `derivationMethod`, `baseTypeQName`, Attribute/AttributeGroups. (Falls `restriction` eigene Facets hat, lege optional einen anonymen `SimpleTypeDef` an oder speichere `inlineFacets`).
     Felder: `{ id: 'ct:' + qnameKey, kind: 'complexType', isAnonymous, name, namespace: targetNamespace, qnameKey, sourceFile: fileName, abstract: ctEl.getAttribute('abstract') === 'true', mixed: ctEl.getAttribute('mixed') === 'true', contentType, derivationMethod, baseTypeQName, resolvedBaseTypeId: null, ownRootCompositor, ownAttributes, ownAttrGroupRefs, hasAnyAttribute, effectiveCompositor: null, effectiveAttributes: [], simpleContentTypeId: null, documentation: parseAnnotation(ctEl) }`.
   - `SimpleTypeDef` (`parseSimpleType(stEl, isAnonymous, syntheticName)`):
     Unterstütze `<restriction base="...">`, `<list itemType="...">` und `<union memberTypes="...">`.
     Lies bei `<restriction>` alle Facets in `facets`:
     `enumerations` (`[{ value: f.getAttribute('value') || '', doc: parseAnnotation(f).summary }]`), `patterns` (`string[]`), `minLength`, `maxLength`, `exactLength` (`<length>`), `minInclusive`, `maxInclusive`, `minExclusive`, `maxExclusive`, `totalDigits`, `fractionDigits`, `whiteSpace`.
     Felder: `{ id: 'st:' + qnameKey, kind: 'simpleType', isAnonymous, name, namespace: targetNamespace, qnameKey, sourceFile: fileName, variety, baseTypeQName, resolvedBaseTypeId: null, primitiveBuiltIn: 'string', itemTypeQName, memberTypeQNames, facets, documentation: parseAnnotation(stEl) }`.
   - `GroupDef` (`id: 'gr:' + qnameKey`, `kind: 'group'`, `rootCompositor`) und `AttrGroupDef` (`id: 'ag:' + qnameKey`, `kind: 'attributeGroup'`, `attributes`, `attrGroupRefs`).

Gib vollständigen, fehlerfreien Code ohne Auslassungen aus.
````

---

## Phase 4: Cross-File Schema-Resolver & Bidirektionaler Abhängigkeits-Index (`#slot-3-resolver`)

- **Aktion:** Kopiere den ausgegebenen JS-Code in `index.html` in `<script id="slot-3-resolver">` (ersetze `/* [PASTE_SLOT_3_RESOLVER] */`).
- **Prüfung im Browser:** In der Konsole (`F12`): `XsdApp.loader.loadDemoSchemas(); console.log(XsdApp.state.registry)` → `objectsById` enthält alle Elemente & Typen aus `common.xsd` UND `order.xsd`, und `ExpressOrderType.effectiveCompositor` enthält sowohl die geerbten Felder von `OrderType` als auch die eigenen Erweiterungsfelder!

````text
Implementiere das Modul für `<script id="slot-3-resolver">` als IIFE `(function(XsdApp) { 'use strict'; ... })(window.XsdApp);`.
Gib NUR den reinen JavaScript-Code aus (ohne `<script>`-Tags).

Nutze `XsdApp.constants`, `XsdApp.state` und `XsdApp.utils`.
Implementiere `XsdApp.resolver = { buildRegistry(filesMap), getObject(objId), findGlobalElements(), getEffectiveObjectModel(objId) }` vollständig.

Anforderungen an `buildRegistry(filesMap)`:
1. Initialisiere das `SchemaRegistry`-Objekt:
   `{ objectsById: new Map(), elementsByQName: new Map(), typesByQName: new Map(), groupsByQName: new Map(), attrGroupsByQName: new Map(), globalAttributesByQName: new Map(), namespaces: new Map(), unresolvedImports: [], unresolvedRefs: [], deps: new Map() }`.
2. Registriere alle geparsten Objekte aus `filesMap`:
   - Sammle bevorzugte Namespace-Präfixe in `registry.namespaces` (ignoriere `XS_NS`, vergebe automatisch `tns`, `ns1`, `ns2` falls ein `targetNamespace` nur als Default-NS ohne Präfix vorkam).
   - **Chameleon-Include-Support:** Wenn Datei A (`targetNamespace: nsA`, `nsA !== ''`) per `kind === 'include'` eine geladene Datei B einbindet, deren `targetNamespace === ''` ist, klone/registriere B's Definitionen unter `nsA` (mit angepassten QNameKeys), sodass Referenzen in `nsA` aufgelöst werden.
   - Lege jedes Objekt in `objectsById` ab und (sofern nicht anonym) in der passenden Lookup-Map (`elementsByQName`, `typesByQName`, `groupsByQName`, `attrGroupsByQName`, `globalAttributesByQName`).
3. Prüfe `imports` jeder Datei:
   - Ignoriere Standard-Namespaces (`XS_NS`, `XSI_NS`, `XML_NS`).
   - Prüfe per Dateiname (`imp.schemaLocation.split(/[\\/]/).pop()`) in `filesMap` ODER (bei `import` ohne/mit Location) ob mindestens eine geladene Datei `parsedSchema.targetNamespace === imp.namespace` besitzt. Falls nein, füge `{ fromFile, kind: imp.kind, namespace: imp.namespace, schemaLocation: imp.schemaLocation }` zu `registry.unresolvedImports` hinzu.
4. Hilfsfunktion `resolveTypeQName(qnameKey, fromObjId)`:
   - Falls `!qnameKey`, gib `'xs:anyType'` zurück.
   - Parse `{ namespace, localName } = parseQNameKey(qnameKey)`.
   - Falls `namespace === XS_NS`: gib `'xs:' + localName` zurück.
   - Suche in `registry.typesByQName.get(qnameKey)`. Falls gefunden, gib `typeObj.id` zurück.
   - Sonst vermerke `{ fromObjId, refKind: 'type', targetQName: qnameKey }` in `unresolvedRefs` und gib `null` zurück.
5. Zyklussichere Modell-Auflösung für alle registrierten Objekte:
   - **SimpleTypes (`resolveSimpleType(st, visited = new Set())`):**
     Löst `resolvedBaseTypeId` auf. Verfolgt rekursiv die Basis-Kette bis zu einem `xs:*`-Typ und setzt `st.primitiveBuiltIn` (z. B. `'string'`, `'decimal'`, `'integer'`, `'boolean'`, `'date'`, `'dateTime'`). Erbt `patterns` sowie `minLength`/`maxLength`, falls der Basistyp ebenfalls ein `SimpleTypeDef` im Registry ist und der Subtyp sie nicht überschreibt.
   - **Attribute & AttributeGroups (`expandAttributes(ownAttrs, attrGroupRefs, ownerId, visitedGroups = new Set())`):**
     Löst bei jedem `AttributeDef` zunächst `refTarget` über `globalAttributesByQName` auf (übernimmt `name`, `namespace`, `typeRef`, `documentation`, behält lokales `use`/`defaultValue`/`fixedValue`) und setzt `resolvedTypeId`. Entfaltet rekursiv alle `attrGroupRefs` (markiert geerbte Attribute mit `inheritedFrom: ag.id`).
   - **Compositor & GroupRefs (`expandCompositor(compNode, ownerId, visitedGroups = new Set())`):**
     Klont `compNode` tief und ersetzt jedes `{ itemKind: 'groupRef', refQName, minOccurs, maxOccurs }` durch `{ itemKind: 'compositor', compositorNode: clonedGroupCompositor }` (wobei `minOccurs`/`maxOccurs` der Referenz übernommen werden; Zyklusschutz über `visitedGroups`). Löst für jedes enthaltene `{ itemKind: 'element', element }` eventuelle `refTarget` auf `elementsByQName` auf und setzt `element.resolvedTypeId` (falls nicht schon durch anonymen Inline-Typ gesetzt).
   - **ComplexTypes (`resolveComplexType(ct, visited = new Set())`):**
     Verhindere Endlosschleifen mit `visited`.
     Setze eigene entfaltete Attribute und eigenen entfalteten Compositor.
     Falls `ct.baseTypeQName`:
     Setze `ct.resolvedBaseTypeId = resolveTypeQName(ct.baseTypeQName, ct.id)`.
     - Falls Basis ein `ComplexTypeDef` im Registry ist: rufe zuerst `resolveComplexType(baseCt, visited)` auf.
       - Attribute zusammenführen: Nimm Kopien von `baseCt.effectiveAttributes` (setze `inheritedFrom = attr.inheritedFrom || baseCt.id`), überschreibe gleichnamige (`name + namespace`) mit eigenen Attributen, und entferne am Ende alle Attribute mit `use === 'prohibited'`.
       - Inhaltsmodell zusammenführen:
         - Bei `derivationMethod === 'extension'`:
           Falls `baseCt.contentType === 'simpleContent'` oder `baseCt.simpleContentTypeId`: übernimm `ct.simpleContentTypeId = baseCt.simpleContentTypeId`.
           Sonst: falls `baseCt.effectiveCompositor` UND eigener Compositor existieren, erzeuge einen kombinierten `sequence`-Compositor (`minOccurs: 1, maxOccurs: 1`) mit beiden als Kind-Items (markiere die Basis-Items mit `inheritedFrom: baseCt.id`). Falls nur einer existiert, nimm diesen.
         - Bei `derivationMethod === 'restriction'`: nutze den eigenen entfalteten Compositor (bzw. `baseCt.simpleContentTypeId` bei `simpleContent`).
     - Falls Basis ein `SimpleTypeDef` oder `'xs:*'` ist (`contentType === 'simpleContent'`): setze `ct.simpleContentTypeId = ct.resolvedBaseTypeId`.
6. Bidirektionalen Abhängigkeits-Index `registry.deps` aufbauen:
   - Initialisiere für jede `id` in `objectsById`: `{ baseTypeId: null, subtypeIds: [], uses: [], usedBy: [] }`.
   - Hilfsfunktion `linkDep(sourceId, targetId, relation, label)`: ignoriert leere oder `'xs:*'`-Ziele, vermeidet Duplikate, fügt in `deps.get(sourceId).uses` `{ targetId, relation, label }` und in `deps.get(targetId).usedBy` `{ sourceId, relation, label }` ein.
   - Verknüpfe:
     - Typ-Vererbung (`baseTypeId` & `subtypeIds` + `linkDep(type.id, baseId, 'base', derivationMethod || 'restricts')`)
     - Globale Elemente -> ihr `resolvedTypeId` (`relation: 'elementType'`, `label: 'type'`)
     - ComplexTypes & Groups -> alle im eigenen Compositor vorkommenden globalen Element-Refs (`'elementRef'`) sowie die `resolvedTypeId` aller direkten/verschachtelten Kind-Elemente (`relation: 'childElement'`, `label: childEl.name + ' [' + formatCardinality(...) + ']'`)
     - ComplexTypes & AttrGroups -> `resolvedTypeId` aller eigenen Attribute (`relation: 'attributeType'`, `label: '@' + attr.name`) sowie referenzierte `groupRef` und `attrGroupRef`.
7. Implementiere zusätzlich:
   - `getObject(objId)`: gibt Objekt aus `state.registry?.objectsById.get(objId)` zurück (und erzeugt für `'xs:*'`-IDs ein leichtgewichtiges Beschreibungs-Objekt `{ id: objId, kind: 'builtInType', name: objId.slice(3), namespace: XS_NS }`).
   - `findGlobalElements()`: gibt alle globalen `ElementDef`s sortiert nach Name zurück (nicht-abstrakte zuerst).
   - `getEffectiveObjectModel(objId)`: liefert ein einheitliches Struktur-Paket `{ obj, targetType, builtInTypeName, compositor, attributes, facets }` egal ob `objId` ein Element, ComplexType, SimpleType oder eine Group ist.

Gib vollständigen, sauberen JavaScript-Code ohne Auslassungen aus.
````

---

## Phase 5: Linker Objekt-Explorer, Navigations-Historie & Rechter 3-Tab-Inspektor (`#slot-4-inspector`)

- **Aktion:** Kopiere den ausgegebenen JS-Code in `index.html` in `<script id="slot-4-inspector">` (ersetze `/* [PASTE_SLOT_4_INSPECTOR] */`).
- **Prüfung im Browser:** Noch fehlt die Bootstrap-Verdrahtung aus Phase 10, aber ein Testaufruf in `F12`:
  `XsdApp.inspector.init(); XsdApp.loader.loadDemoSchemas();`
  füllt bereits sofort die komplette linke Objekt-Liste, die Breadcrumbs und das rechte Detail-Panel mit Dokumentation, Attributen, Enumerations und klickbaren Abhängigkeiten!

````text
Implementiere das Modul für `<script id="slot-4-inspector">` als IIFE `(function(XsdApp) { 'use strict'; ... })(window.XsdApp);`.
Gib NUR den reinen JavaScript-Code aus (ohne `<script>`-Tags).

Verfügbare Schnittstellen:
- `XsdApp.state` (`registry`, `selectedId`, `history`, `historyIndex`, `activeInspectorTab`, `searchQuery`, `explorerFilter`, `namespaceFilter`)
- `XsdApp.bus` (`on`, `emit`: `'schemas:changed'`, `'selection:changed'`, `'ui:inspectorTabChanged'`)
- `XsdApp.utils` (`escapeHtml`, `parseQNameKey`, `formatCardinality`)
- `XsdApp.resolver` (`getObject`, `getEffectiveObjectModel`)

Verbindliche DOM-IDs:
- Explorer: `#explorer-search`, `#explorer-ns-select`, `#explorer-type-filters` (Buttons mit `[data-filter]`), `#explorer-stats`, `#explorer-list`
- Navigation: `#nav-btn-back`, `#nav-btn-forward`, `#nav-breadcrumbs`
- Rechter Inspektor: `#inspector-header`, `#tab-insp-doc`, `#tab-insp-attrs`, `#tab-insp-deps`, `#inspector-content`

Implementiere `XsdApp.inspector = { init, selectObject, goBack, goForward, renderExplorer, renderBreadcrumbs, renderInspector }` vollständig:

1. `init()`:
   - Bindet `input`-Event auf `#explorer-search` -> aktualisiert `state.searchQuery` und ruft `renderExplorer()`.
   - Bindet `change` auf `#explorer-ns-select` -> aktualisiert `state.namespaceFilter` und ruft `renderExplorer()`.
   - Bindet Klicks auf `#explorer-type-filters [data-filter]` -> setzt Klasse `active`, aktualisiert `state.explorerFilter` und ruft `renderExplorer()`.
   - Event-Delegation auf `#explorer-list` für Klicks auf `[data-obj-id]` -> `selectObject(id)`.
   - Bindet `#nav-btn-back` -> `goBack()`, `#nav-btn-forward` -> `goForward()`, sowie Klicks in `#nav-breadcrumbs [data-obj-id]`.
   - Bindet Inspektor-Tabs (`#tab-insp-doc`, `#tab-insp-attrs`, `#tab-insp-deps`) -> setzt `state.activeInspectorTab`, aktualisiert `active`-Klasse, emittiert `'ui:inspectorTabChanged'` und ruft `renderInspector()`.
   - Event-Delegation auf `#inspector-content`:
     - Klick auf `[data-nav-id]` -> `selectObject(navId)`
     - Klick auf `[data-build-xml-id]` -> ruft `XsdApp.builder?.startFromObject?.(id, true)` und `XsdApp.app?.switchMainTab?.('builder')` auf.
   - Abonniert `XsdApp.bus.on('schemas:changed', ...)` -> aktualisiert Namespace-Dropdown `#explorer-ns-select`, ruft `renderExplorer()`, `renderBreadcrumbs()`, `renderInspector()`.
   - Abonniert `XsdApp.bus.on('selection:changed', ...)` -> markiert aktives Element in `#explorer-list`, ruft `renderBreadcrumbs()` und `renderInspector()`.

2. `selectObject(objId, options = { pushHistory: true })`:
   - Prüft, ob `objId` existiert (`XsdApp.resolver.getObject(objId)`).
   - Falls `options.pushHistory !== false` und `state.selectedId !== objId`: schneidet `state.history` hinter `state.historyIndex` ab, hängt `objId` an (max. 50 Einträge) und setzt `state.historyIndex = state.history.length - 1`.
   - Setzt `state.selectedId = objId` und emittiert `XsdApp.bus.emit('selection:changed', { objId, fromHistory: !options.pushHistory })`.

3. `renderExplorer()`:
   - Zeigt bei leerem `state.registry` einen freundlichen Hinweis.
   - Filtert `state.registry.objectsById`:
     - Verstecke anonyme Inline-Typen (`obj.isAnonymous`), AUSSER `state.searchQuery.trim().length > 0` trifft auf ihren Namen oder ihre Doku zu.
     - Filter nach `state.namespaceFilter` (`'all'` oder `obj.namespace === state.namespaceFilter`).
     - Filter nach `state.explorerFilter` (`'all'`, `'element'`, `'complexType'`, `'simpleType'`, `'group'` [trifft `'group'` und `'attributeGroup'`]).
     - Volltextsuche über `obj.name`, `obj.qnameKey` und `obj.documentation?.summary`.
   - Gruppiert Treffer übersichtlich nach Kategorie (`Globale Elemente`, `ComplexTypes`, `SimpleTypes`, `Gruppen & Attributgruppen`), sortiert alphabetisch, rendert farbige Typ-Badges (`EL`, `CT`, `ST`, `GR`, `AG`), Objektname, Kurz-Doku-Zeile (falls vorhanden) und Quell-Datei (`sourceFile`). Aktualisiert `#explorer-stats`.

4. `renderInspector()`:
   - Zeigt in `#inspector-header` Typ-Badge, `obj.name`, `obj.namespace || '(kein Namespace)'`, `obj.sourceFile`, sowie bei Elementen/ComplexTypes direkt einen kompakten Aktions-Button `⚡ Im XML-Baukasten öffnen` (`data-build-xml-id="..."`).
   - Rendert je nach `state.activeInspectorTab`:
     - **Tab `'doc'` (Erläuterung & Übersicht):**
       - Eigenschafts-Grid: Objektart, Namespace, Quelldatei, Zieltyp / Basistyp (als klickbarer Link `data-nav-id`!), Kardinalität, `abstract`, `mixed`, `nillable`, `defaultValue`/`fixedValue`, `contentType`/`derivationMethod`.
       - Dokumentations-Sektion: Alle `obj.documentation.docs` (mit Sprach-Label falls `lang` gesetzt). WICHTIG: Falls `obj.kind === 'element'` selbst keine Dokumentation hat, aber sein `targetType` eine Dokumentation besitzt, zeige diese mit Hinweis *"Dokumentation vom Typ <TypName>:"* an! Zeige außerdem vorhandene `appinfos` in einem `<pre>`-Block.
       - Schnelle Übersicht der direkten Kind-Elemente (falls ComplexType/Element mit Kindern), jeweils klickbar!
     - **Tab `'attrs'` (Attribute & Einschränkungen):**
       - Vollständige Tabelle aller `effectiveAttributes` (aus `getEffectiveObjectModel`): `@Name`, Pflicht-Badge (`required` rot, `optional` grau), klickbarer Typ-Link, `Default/Fixed`, Herkunft (`eigen` oder Link auf geerbten Basistyp/AttrGroup) und `documentation.summary`.
       - Sektion **Facets & Enumerations** (falls `facets` am Objekt oder seinem Ziel-SimpleType vorhanden sind): Chips für `primitiveBuiltIn`, `patterns`, `minLength`/`maxLength`/`exactLength`, `minInclusive`..`maxExclusive`, `totalDigits`/`fractionDigits`, sowie eine saubere Tabelle aller `enumerations` (`Wert` | `Erläuterung`).
     - **Tab `'deps'` (Abhängigkeiten):**
       - Nutzt `state.registry.deps.get(obj.id)` (falls ein lokales Element gewählt ist, zeige zusätzlich die Abhängigkeiten seines `resolvedTypeId`).
       - Sektion 1: **Vererbungskette (Basistypen)** (kompletter Pfad nach oben, klickbar) & **Abgeleitete Subtypen** (`subtypeIds`, klickbar).
       - Sektion 2: **Wo verwendet? (`usedBy` – Eingehende Referenzen)** mit Relation-Badge und Quell-Datei.
       - Sektion 3: **Referenzierte Objekte (`uses` – Ausgehende Referenzen)** mit Label (z. B. Feldname + Kardinalität) und klickbarem Ziel.

Gib vollständigen, direkt lauffähigen Code ohne Platzhalter aus.
````

---

## Phase 6: SVG Pan/Zoom-Engine & Ansicht 1: Horizontaler XSD-Strukturbaum (`#slot-5-tree-view`)

- **Aktion:** Kopiere den ausgegebenen JS-Code in `index.html` in `<script id="slot-5-tree-view">` (ersetze `/* [PASTE_SLOT_5_TREE_VIEW] */`).
- **Prüfung im Browser:** In `F12`: `XsdApp.treeView.init(); XsdApp.loader.loadDemoSchemas(); XsdApp.treeView.render(XsdApp.state.selectedId);` → zeichnet sofort den interaktiven horizontalen XSD-Strukturbaum mit Pan/Zoom und `[+]`/`[−]`-Knoten!

````text
Implementiere das Modul für `<script id="slot-5-tree-view">` als IIFE `(function(XsdApp) { 'use strict'; ... })(window.XsdApp);`.
Gib NUR den reinen JavaScript-Code aus (ohne `<script>`-Tags).

Verfügbare Schnittstellen:
- `XsdApp.state` (`registry`, `selectedId`, `activeMainTab`, `expandedTreePaths`)
- `XsdApp.bus` (`on`, `emit`)
- `XsdApp.utils` (`escapeHtml`, `formatCardinality`, `downloadTextFile`)
- `XsdApp.resolver` (`getObject`, `getEffectiveObjectModel`)
- `XsdApp.inspector.selectObject(objId)`

Verbindliche DOM-IDs:
- `#diagram-svg-container`, `#diagram-svg`, `<g id="diagram-viewport">`, `#diagram-empty-state`, `#diagram-tooltip`

Implementiere zwei Objekte vollständig:

1. `XsdApp.svgViewport`:
   - `createController(svgEl, viewportGroupId)`:
     Verwaltet `{ x: 40, y: 40, scale: 1 }` auf `<g id="${viewportGroupId}">` via Attribut `transform="translate(x,y) scale(scale)"`.
     - Mausrad (`wheel` mit `preventDefault`): zoomt sanft um den Mauszeiger (`scale` begrenzt auf `0.15` bis `3.0`).
     - Maus-Drag (`mousedown` auf Hintergrund/SVG, `mousemove`, `mouseup`): verschiebt `x, y` flüssig (unterscheidet echten Drag `> 4px` von einem normalen Klick auf Knoten!).
     - Methoden des Controllers: `zoomIn()`, `zoomOut()`, `setTransform(x, y, scale)`, `fitToScreen(padding = 48)` (berechnet über `viewportGroup.getBBox()` und `svgEl.clientWidth`/`clientHeight` die optimale Skalierung <= 1.2 und Zentrierung), `exportSvg(fileName = 'xsd-diagram.svg')` (klont `svgEl`, setzt `xmlns="http://www.w3.org/2000/svg"`, überträgt berechnete Hintergrundfarbe & Styles und lädt per `downloadTextFile(..., 'image/svg+xml')` herunter).
   - Speichere in `treeView.init()` die Hauptinstanz für `#diagram-svg` / `'diagram-viewport'` zusätzlich unter `XsdApp.svgViewport.mainCtrl`, damit `#slot-6-uml-view` und die Toolbar in `#slot-9-bootstrap` denselben Controller nutzen!

2. `XsdApp.treeView = { init, render, expandAll, collapseAll }`:
   - `init()`:
     Erzeugt `XsdApp.svgViewport.mainCtrl` (falls noch nicht vorhanden).
     Abonniert `XsdApp.bus.on('selection:changed', ({ objId }) => { if (XsdApp.state.activeMainTab === 'tree') render(objId, true); })` und `XsdApp.bus.on('schemas:changed', () => { state.expandedTreePaths.clear(); if (state.activeMainTab === 'tree') render(state.selectedId, true); })`.
   - Visueller Baum-Aufbau aus `rootObjId` (XMLSpy-Stil, horizontal von links nach rechts):
     - Blende `#diagram-empty-state` ein, falls `!state.registry || !rootObjId`, sonst verstecke `#diagram-empty-state`.
     - Lege beim erstmaligen Rendern einer neuen Wurzel automatisch `"root"` und die erste Kind-Ebene in `state.expandedTreePaths` an.
     - Baue rekursiv `VisualNode`-Objekte mit `pathKey`, `kind` (`'element' | 'compositor' | 'typeRoot'`), `label`, `subLabel`, `cardinality`, `isOptional` (`minOccurs === 0`), `attrCount`, `docSummary`, `navObjId`, `hasExpandableChildren`, `isExpanded`, `isCycle`, `children: []`:
       - Element-/Typ-Box: `w = 216, h = 54`.
       - Kompositor-Pill (`sequence`, `choice`, `all`): `w = 74, h = 34`, Symboltext `•••` (`sequence`), `⑂` (`choice`), `≡` (`all`) plus optionales Kardinalitäts-Label falls `!== '1..1'`.
       - **Zyklusschutz:** Führe entlang jedes Astes ein `Set` `ancestorTypeIds`. Tritt dieselbe `targetType.id` erneut auf, setze `isCycle = true` (`↻ Rekursiv`-Badge) und klappe diesen Knoten nur dann weiter auf, wenn sein spezifischer `pathKey` explizit vom Nutzer in `state.expandedTreePaths` aktiviert wurde!
   - Deterministischer Layout-Algorithmus:
     - `GAP_X = 68`, `GAP_Y = 16`.
     - Bottom-Up: `node.subtreeH = (!node.children.length) ? node.h : Math.max(node.h, sum(c.subtreeH) + (n - 1) * GAP_Y)`.
     - Top-Down: `node.x = x`; verteile `children` vertikal ab `topY`, setze `node.y = (firstChildCenterY + lastChildCenterY) / 2 - node.h / 2` (bzw. `topY` ohne Kinder).
   - Sauberes SVG-Rendering in `<g id="diagram-viewport">`:
     - Zeichne glatte kubische Bézier-Kanten (`<path fill="none" ...>`) vom rechten Rand des Elternknotens zum linken Rand jedes Kindknotens.
     - Zeichne für Element-/Typ-Knoten: `<rect rx="8">` (durchgezogen bei Pflicht, `stroke-dasharray="5,3"` bei optional `minOccurs === 0`; hervorgehobener Leuchtrahmen falls `navObjId === state.selectedId`), farbiger linker Streifen (`4px`), fettgedruckter Name (sauber gekürzt falls > 22 Zeichen), Typname darunter, `@N`-Attribut-Badge rechts oben falls `attrCount > 0`, Kardinalitäts-Badge rechts unten falls `cardinality !== '1..1'`.
     - Zeichne rechts am Knoten bei `hasExpandableChildren` einen klickbaren runden `[+]`- bzw. `[−]`-Button (`r="9"`), der `e.stopPropagation()` aufruft, `pathKey` in `state.expandedTreePaths` toggelt und `render(rootObjId, false)` neu zeichnet (ohne den aktuellen Kamerazoom zu verwerfen!).
     - Klick auf eine Knoten-Box selektiert `navObjId` im Inspektor; Hover mit Maus zeigt `#diagram-tooltip` mit vollem Namen, Typ, Kardinalität und `docSummary`.
   - `expandAll(maxDepth = 3)` und `collapseAll()`: befüllt bzw. reduziert `state.expandedTreePaths`, rendert neu und ruft `mainCtrl.fitToScreen()` auf.

Gib vollständigen, fehlerfreien Code ohne Auslassungen aus.
````

---

## Phase 7: Ansicht 2: UML-ähnlicher Typ-Abhängigkeitsgraph (`#slot-6-uml-view`)

- **Aktion:** Kopiere den ausgegebenen JS-Code in `index.html` in `<script id="slot-6-uml-view">` (ersetze `/* [PASTE_SLOT_6_UML_VIEW] */`).
- **Prüfung im Browser:** In `F12`: `XsdApp.umlView.init(); XsdApp.state.activeMainTab = 'uml'; XsdApp.umlView.render(XsdApp.state.selectedId, 1);` → zeigt die detaillierte UML-Kompartment-Box in der Mitte, Vererbungspfeile (`extends`/`restricts`) und alle eingehenden/ausgehenden Referenzen!

````text
Implementiere das Modul für `<script id="slot-6-uml-view">` als IIFE `(function(XsdApp) { 'use strict'; ... })(window.XsdApp);`.
Gib NUR den reinen JavaScript-Code aus (ohne `<script>`-Tags).

Verfügbare Schnittstellen:
- `XsdApp.state` (`registry`, `selectedId`, `activeMainTab`, `umlDepth`)
- `XsdApp.bus` (`on`)
- `XsdApp.utils` (`escapeHtml`, `formatCardinality`)
- `XsdApp.resolver` (`getObject`, `getEffectiveObjectModel`)
- `XsdApp.inspector.selectObject(objId)`
- `XsdApp.svgViewport.mainCtrl` (steuert `#diagram-svg` und `<g id="diagram-viewport">`)

Implementiere `XsdApp.umlView = { init, render(focusObjId, depth = XsdApp.state.umlDepth) }` vollständig:

1. `init()`:
   - Abonniert `XsdApp.bus.on('selection:changed', ({ objId }) => { if (XsdApp.state.activeMainTab === 'uml') render(objId, XsdApp.state.umlDepth); })` und `XsdApp.bus.on('schemas:changed', () => { if (XsdApp.state.activeMainTab === 'uml') render(XsdApp.state.selectedId, XsdApp.state.umlDepth); })`.

2. `<defs>` Pfeilspitzen in `#diagram-svg`:
   - Stelle sicher, dass `<defs>` in `#diagram-svg` zwei saubere SVG-`<marker>` enthält:
     - `#marker-uml-inherit`: hohles Dreieck (UML-Generalisierungspfeil, `fill="var(--bg-canvas)" stroke="#a78bfa" stroke-width="1.8"`).
     - `#marker-uml-ref`: gefüllte gerichtete Pfeilspitze (`fill="#64748b"`).

3. Nachbarschafts-Extraktion & Spalten-Layout (`render(focusObjId, depth)`):
   - Falls `!state.registry || !focusObjId`, zeige `#diagram-empty-state` und kehre zurück; sonst blende `#diagram-empty-state` aus.
   - Falls `focusObjId` ein lokales Element (`le:...`) ist, nutze dessen `resolvedTypeId` (sofern vorhanden und kein `xs:*`), damit ein echtes globales Objekt im Zentrum steht.
   - Nutze `state.registry.deps` für ein übersichtliches geschichtetes Spalten-Layout:
     - **Spalte 0 (Mitte, `x = 0`):** Das Fokus-Objekt als detaillierte **UML-Kompartment-Box (`width = 280`, dynamische Höhe)**:
       - Header: Stereotyp `«element»` / `«complexType»` / `«simpleType»` / `«group»`, fettgedruckter Name, Quell-XSD (`sourceFile`).
       - Trennlinie + Attribut-Sektion: Bis zu 10 `effectiveAttributes` im Format `@name : TypeName [req/opt]` (bei mehr: `+ N weitere Attribute`).
       - Trennlinie + Inhalts-/Werte-Sektion:
         - Bei ComplexType / Element / Group: Bis zu 12 direkte Kind-Elemente aus dem Compositor (`childName : TypeName [min..max]`).
         - Bei SimpleType: `primitiveBuiltIn` sowie bis zu 10 `enumerations` oder Facets (`pattern`, `min/max`).
     - **Spalte -1 (Links, `x = -390`):** Direkter `baseTypeId` (ganz oben mit violetter Hervorhebung) + eingehende Verwender aus `usedBy` (gedeckelt auf max. 20 Boxen + Hinweis-Knoten falls mehr).
     - **Spalte +1 (Rechts, `x = +410`):** Abgeleitete `subtypeIds` (oben hervorgehoben) + ausgehende Referenzen aus `uses` (gedeckelt auf max. 20 Boxen).
     - **Optional bei `depth === 2`:** Spalte `-2` (`x = -740`, Verwender/Basistypen von Spalte `-1`, max. 14) und Spalte `+2` (`x = +760`, Ziele/Subtypen von Spalte `+1`, max. 14), ohne bereits platzierte `objId`s doppelt zu zeichnen!
   - Nachbarknoten werden als kompakte UML-Karten (`width = 230, height = 58`) mit Stereotyp, farbigem Akzentstreifen je Objektart (`el`, `ct`, `st`, `gr`), Name und Namespace/Datei gezeichnet.
   - Zentriere jede Spalte vertikal um `y = 0`.

4. Kanten & Interaktion:
   - Zeichne zuerst die Kanten (hinter den Boxen) als glatte kubische Bézier-Pfade zwischen den Seitenrändern der jeweiligen Boxen:
     - **Vererbung (`relation === 'base'`):** Kante zeigt IMMER vom Subtyp zum Basistyp mit `marker-end="url(#marker-uml-inherit)"`, violetter Strichfarbe (`#a78bfa`), gestrichelt bei `restricts`, durchgezogen bei `extends`, inklusive kleinem lesbarem Label-Rechteck auf dem Mittelpunkt der Kurve (`extends` / `restricts`).
     - **Referenz (`elementType`, `childElement`, `attributeType`, `groupRef`):** Gerichtete Kurve von Quelle zu Ziel mit `marker-end="url(#marker-uml-ref)"` und kompaktem Kanten-Label (`label` gekürzt auf max. 20 Zeichen).
   - Klick auf jeden beliebigen Knoten im Graphen ruft `XsdApp.inspector.selectObject(nodeId)` auf (wodurch der angeklickte Knoten nahtlos ins Zentrum rückt!).
   - Hover auf Knoten blendet `#diagram-tooltip` mit `documentation.summary` ein.
   - Rufe am Ende von `render()` `XsdApp.svgViewport.mainCtrl?.fitToScreen(50)` auf.

Gib vollständigen, lauffähigen Code ohne Platzhalter aus.
````

---

## Phase 8: Exemplarischer XML-Instanz-Baukasten & Musterwert-Generator (`#slot-7-xml-builder`)

- **Aktion:** Kopiere den ausgegebenen JS-Code in `index.html` in `<script id="slot-7-xml-builder">` (ersetze `/* [PASTE_SLOT_7_XML_BUILDER] */`).
- **Prüfung im Browser:** In `F12`: `XsdApp.builder.init(); XsdApp.loader.loadDemoSchemas(); XsdApp.builder.startFromObject('el:{urn:demo:order}Order', true);` → erzeugt sofort einen vollständigen `state.xmlInstance`-Baum inkl. Musterwerten und rendert den interaktiven Formular-/Baum-Editor in `#builder-tree-editor`!

````text
Implementiere das Modul für `<script id="slot-7-xml-builder">` als IIFE `(function(XsdApp) { 'use strict'; ... })(window.XsdApp);`.
Gib NUR den reinen JavaScript-Code aus (ohne `<script>`-Tags).

Verfügbare Schnittstellen:
- `XsdApp.state` (`registry`, `xmlInstance`, `selectedInstanceUid`, `validationIssues`)
- `XsdApp.bus` (`on`, `emit`: `'schemas:changed'`, `'instance:changed'`, `'instance:selectNode'`, `'status:notify'`)
- `XsdApp.utils` (`uid`, `escapeHtml`, `formatCardinality`)
- `XsdApp.resolver` (`getObject`, `findGlobalElements`, `getEffectiveObjectModel`)

Verbindliche DOM-IDs:
- `#builder-root-select`, `#btn-builder-init-required`, `#btn-builder-generate-sample`, `#builder-tree-editor`

Exakte Struktur eines `InstanceNode`:
`{ uid, localName, namespace, qnameKey, schemaElement, schemaTypeId, xsiTypeOverride: null, isUnknown: false, textValue: '', choiceSelections: {}, attributes: [{ name, namespace, enabled, value, schemaAttr, isUnknown: false }], children: [] }`

Implementiere `XsdApp.builder = { init, populateRootSelect, startFromObject, createInstanceTree, generateSampleValue, renderEditor, focusInstanceNode }` vollständig:

1. `populateRootSelect()`:
   - Befüllt `#builder-root-select` mit allen globalen Elementen aus `XsdApp.resolver.findGlobalElements()` (`value = el.id`, Text = `el.name + (el.namespace ? '  [' + el.namespace + ']' : '')`).

2. `generateSampleValue(typeIdOrObj, schemaElOrAttr = null)`:
   - Nutzt zuerst `fixedValue` oder `defaultValue`, falls am Element/Attribut gesetzt.
   - Löst SimpleType-Kette / Facets auf:
     - Falls `facets?.enumerations?.length > 0`: gib `facets.enumerations[0].value` zurück.
     - Prüfe bekannte Muster in `facets?.patterns?.[0]`: z. B. falls Pattern nur Ziffern `[0-9]{n}` verlangt -> `'1'.padEnd(n, '2')`; falls `[A-Z]{2,3}` -> `'DEU'`.
     - Sonst nach `primitiveBuiltIn` (bzw. `xs:*`-Name):
       `'boolean'` -> `'true'`; `'integer'|'int'|'long'|'short'|'byte'|'positiveInteger'|'nonNegativeInteger'` -> `facets?.minInclusive || '1'`; `'decimal'|'double'|'float'` -> `facets?.minInclusive || '49.90'`; `'date'` -> `'2026-03-15'`; `'dateTime'` -> `'2026-03-15T09:30:00Z'`; `'time'` -> `'09:30:00'`; `'anyURI'` -> `'https://example.org/item'`; `'ID'` -> `'ID_' + uid('x')`; sonst String (beachte `minLength` / `maxLength` / `exactLength`, z. B. Feldname + `'-1'` passend zugeschnitten/aufgefüllt).

3. `createInstanceTree(elementDef, options = { populateSamples: false, visitedTypes: new Set(), depth: 0 })`:
   - Bestimmt den effektiven Typ über `getEffectiveObjectModel(elementDef.id)` (unter Berücksichtigung eines evtl. späteren `xsiTypeOverride`).
   - Baut `attributes`: für jedes `attr` in `effectiveAttributes`: `enabled = (attr.use === 'required' || attr.fixedValue != null || (options.populateSamples && attr.defaultValue != null))`, `value = attr.fixedValue ?? attr.defaultValue ?? (enabled && options.populateSamples ? generateSampleValue(attr.resolvedTypeId, attr) : '')`.
   - Falls Blatt-Element (`SimpleType`, `'xs:*'` oder `ComplexType` mit `contentType === 'simpleContent'`): setzt `textValue = elementDef.fixedValue ?? elementDef.defaultValue ?? (options.populateSamples ? generateSampleValue(targetType || builtInTypeName, elementDef) : '')`.
   - Falls `compositor` vorhanden und Zyklusschutz erlaubt (`!visitedTypes.has(typeId)` oder `depth < 6` für Pflichtfelder, wobei rekursive Selbstreferenzen max. 1x geöffnet werden):
     Traversiert `instantiateCompositor(compNode)`:
     - Bei `'sequence'` und `'all'`: iteriert über `compNode.items`. Für jedes `element`-Item mit `minOccurs >= 1` erzeuge `Math.min(el.minOccurs, 5)` Kind-`InstanceNode`s; für verschachtelte `'compositor'`-Items rufe rekursiv auf falls `comp.minOccurs >= 1`.
     - Bei `'choice'`: falls `compNode.minOccurs >= 1` (oder `options.populateSamples === true`) und `compNode.items.length > 0`: setze `node.choiceSelections[compNode.nodeId] = 0` und instanziiere Zweig `0` (selbst wenn das Element in Zweig 0 `minOccurs === 0` hat, erzeuge beim aktiven Choice-Zweig mindestens 1 Knoten, damit der gewählte Zweig sofort sichtbar und bearbeitbar ist!). Falls `compNode.minOccurs === 0` und `!populateSamples`, setze `choiceSelections[compNode.nodeId] = -1` (kein Zweig aktiv).

4. `startFromObject(objId, withSampleValues = false)`:
   - Falls `objId` ein globales Element ist, nutze es direkt. Falls `objId` ein `ComplexType` ist, suche zuerst ein globales Element mit diesem Typ; existiert keines, erzeuge ein temporäres Wurzel-`ElementDef` (`name: obj.name.replace(/Type$/, '') || 'Root'`, `namespace: obj.namespace`, `resolvedTypeId: obj.id`), damit der Nutzer AUCH reine ComplexTypes exemplarisch als XML-Struktur aufbauen kann!
   - Setzt `state.xmlInstance = createInstanceTree(elDef, { populateSamples: withSampleValues, visitedTypes: new Set(), depth: 0 })`, synchronisiert `#builder-root-select`, ruft `renderEditor()` auf und emittiert `XsdApp.bus.emit('instance:changed', { reason: 'init' })`.

5. Interaktiver Baukasten-Editor (`renderEditor()` in `#builder-tree-editor`):
   - Falls `!state.xmlInstance`: zeige Start-Karte mit Hinweis auf `#builder-root-select`, Pflichtstruktur-Button und XML-Import-Button.
   - Sonst rendere rekursiv strukturierte, übersichtliche Knoten-Karten (`data-instance-uid="${node.uid}"`):
     - **Kopfzeile:** Auf-/Zuklapp-Button, Tag-Name `<localName>`, Typ-Badge (klickbar -> zeigt Typ rechts im Inspektor!), rotes Fehler-Badge falls `state.validationIssues` Fehler für `node.uid` enthält, sowie Aktionsbuttons:
       - `[+ Klonen]` (falls Eltern-Schema `maxOccurs === 'unbounded'` oder Anzahl gleichnamiger Geschwister `< maxOccurs`)
       - `[↑]` / `[↓]` (Geschwister-Reihenfolge tauschen)
       - `[✕]` (Entfernen für alle Nicht-Root-Knoten).
     - **Subtyp-Auswahl (`xsi:type`):** Besitzt der Basis-ComplexType des Knotens in `state.registry.deps` abgeleitete `subtypeIds.length > 0`, zeige ein Dropdown `Konkreter Typ (xsi:type)` mit Basis + allen Subtypen! Beim Wechsel werden neue Pflichtattribute & Pflichtkinder des gewählten Subtyps ergänzt und `'instance:changed'` ausgelöst.
     - **Attribute-Bereich:** Kompakte Grid-Zeilen für alle `node.attributes`. Pflichtattribute (`use === 'required'`) haben ein festes `@name *`-Label; optionale Attribute eine Checkbox (`enabled`). Eingabefeld je nach Attribut-SimpleType: `<select>` bei `enumerations` (Optionen zeigen `val` + Doku!), `<select>` (`true`/`false`) bei `boolean`, sonst `<input type="text">` mit `placeholder` (Typ + Pattern/Länge). Änderungen aktualisieren live `attr.value` und emittieren `'instance:changed'` (ohne beim Tippen den Fokus des `<input>`-Feldes zu verlieren! Nutze bei Text-Inputs direktes State-Update + `'instance:changed'`, und rufe `renderEditor()` nur bei Strukturänderungen wie Add/Remove/Choice/Type-Switch komplett neu auf!).
     - **Blattwert-Eingabe:** Falls der Knoten einfachen Textinhalt trägt (`SimpleType`, `xs:*`, `simpleContent`, `mixed` oder `isUnknown` ohne Kinder): passendes `<select>` (bei Enum/Boolean) oder `<input>`/`<textarea>` mit Live-Update ohne Fokusverlust.
     - **`<xs:choice>`-Umschalter:** Für jeden `<xs:choice>`-Kompositor im effektiven Typ des Knotens rendere eine klare Auswahl-Box `⑂ Auswahl (Choice):` mit `<select>` über alle Zweige (inkl. Option `(Keine Auswahl)` falls `choice.minOccurs === 0`). Wechselt der Nutzer den Zweig, entferne die Kind-Instanzen der anderen Zweige dieser Choice, erzeuge das Kind des neu gewählten Zweigs, rufe `renderEditor()` auf und emittiere `'instance:changed'`.
     - **`+ Kind-Element hinzufügen`-Leiste:** Ermittle alle im effektiven Typ (bzw. aktiven Choice-Zweig) erlaubten Kind-`ElementDef`s, deren aktuelle Anzahl in `node.children` kleiner als `maxOccurs` ist, und rendere klickbare `+ <ElementName> (min..max)`-Buttons, die per `createInstanceTree` einen neuen Kindknoten an der laut `sequence` passenden Position einfügen!

6. `init()` & `focusInstanceNode(uid)`:
   - Bindet `#btn-builder-init-required` (`startFromObject(select.value, false)`), `#btn-builder-generate-sample` (`startFromObject(select.value, true)`), abonniert `'schemas:changed'` (`populateRootSelect()`) und `'instance:selectNode'` (`focusInstanceNode(uid)`).

Gib vollständigen, sauberen Code ohne Auslassungen aus.
````

---

## Phase 9: XML-Import, XSD-Validierungs-Engine, XML-Serializer & Grafischer Instanzbaum (`#slot-8-xml-io-validator`)

- **Aktion:** Kopiere den ausgegebenen JS-Code in `index.html` in `<script id="slot-8-xml-io-validator">` (ersetze `/* [PASTE_SLOT_8_XML_IO_VALIDATOR] */`).
- **Prüfung im Browser:** Jetzt sind XML-Code-Ausgabe, Live-XSD-Validierung, grafisches XML-Instanz-SVG und der Import bestehender `.xml`-Dateien komplett einsatzbereit!

````text
Implementiere das Modul für `<script id="slot-8-xml-io-validator">` als IIFE `(function(XsdApp) { 'use strict'; ... })(window.XsdApp);`.
Gib NUR den reinen JavaScript-Code aus (ohne `<script>`-Tags).

Verfügbare Schnittstellen:
- `XsdApp.constants`, `XsdApp.state`, `XsdApp.bus`, `XsdApp.utils`, `XsdApp.resolver`, `XsdApp.builder`, `XsdApp.svgViewport`

Verbindliche DOM-IDs:
- Vorschau & Steuerung: `#chk-builder-comments`, `#builder-view-modes` (`[data-builder-view="split|visual|code"]`), `#btn-copy-xml`, `#btn-download-xml`, `#btn-builder-validate`, `#btn-builder-import-xml`
- Panes: `#panel-main-builder`, `#builder-preview-pane`, `#builder-xml-code-wrap`, `#builder-xml-output`, `#builder-visual-svg-wrap`, `#builder-instance-svg` (mit `<g id="instance-svg-viewport">`)
- Validierungs-Drawer: `#builder-validation-drawer`, `#validation-summary-badge`, `#validation-issues-list`
- XML-Import-Modal: `#modal-xml-import`, `#input-xml-file`, `#textarea-xml-import`, `#xml-import-error`, `#btn-confirm-xml-import`, `#btn-cancel-xml-import`

Implementiere `XsdApp.xmlIO = { init, serializeToXml, validateInstance, importXmlText, renderPreviewAndValidation, renderInstanceSvg }` vollständig:

1. `serializeToXml(rootInstance, options = { includeComments: XsdApp.state.includeDocComments })`:
   - Gibt `''` zurück falls `!rootInstance`.
   - Sammelt alle im Baum vorkommenden nicht-leeren Namespaces (`node.namespace`, aktivierte qualifizierte Attribute, sowie `XSI_NS` falls irgendwo `xsiTypeOverride` gesetzt ist).
   - Baut auf dem Wurzelelement saubere `xmlns`-Deklarationen auf: Nutze bevorzugte Präfixe aus `state.registry?.namespaces` (oder `ns1`, `ns2`; falls nur ein Haupt-Namespace am Root genutzt wird, gern `xmlns="..."` oder `xmlns:tns="..."` konsistent auf allen qualifizierten Knoten).
   - Formatiert mit `<?xml version="1.0" encoding="UTF-8"?>\n`, 2 Leerzeichen Einrückung pro Ebene, maskierten XML-Werten (`escapeXml`).
   - Falls `options.includeComments` aktiv ist und `node.schemaElement?.documentation?.summary` existiert: füge über dem Element `<!-- ... -->` ein (`--` sicher durch `- -` ersetzen).
   - Leere Elemente ohne Text und ohne Kinder als `<tag .../>`, sonst `<tag>wert</tag>` bzw. mehrzeilig mit Kindern.

2. `validateInstance(rootInstance)`:
   - Gibt Array von `ValidationIssue` zurück: `{ severity: 'error'|'warning', instanceUid, path, code, message }`.
   - Prüft rekursiv für jeden `InstanceNode`:
     a) **Unbekanntes Element / Attribut:** `node.isUnknown` -> Error `UNKNOWN_ELEMENT`; `attr.isUnknown && !targetType?.hasAnyAttribute` -> Error `UNKNOWN_ATTRIBUTE`.
     b) **Attribute:** Für jedes `attr` mit `schemaAttr`:
        - `schemaAttr.use === 'required' && !attr.enabled` -> Error `ATTR_REQUIRED`.
        - Falls `attr.enabled`: prüfe `fixedValue` (`ATTR_FIXED`) und prüfe `attr.value` mit `validateSimpleValue(attr.value, schemaAttr.resolvedTypeId, ...)`!
     c) **Kompositor, Kardinalitäten, Reihenfolge & Choice:**
        - Falls effektiver Typ einen `compositor` besitzt:
          - Sammle alle erwarteten `ElementDef`s. Prüfe in `'sequence'` und `'all'` für jedes Element, ob die Anzahl passender Kinder in `node.children` `>= minOccurs` (`MISSING_REQUIRED`) und `<= maxOccurs` (`MAX_OCCURS`) ist.
          - Prüfe in `'sequence'`, ob die vorhandenen bekannten Kinder streng monoton gemäß ihrer Partikel-Position auftreten (`SEQUENCE_ORDER`).
          - Prüfe in jedem `'choice'`-Kompositor: Falls `choice.minOccurs >= 1` und kein Zweig passende Kinder in `node.children` hat -> `CHOICE_EMPTY`. Falls `choice.maxOccurs === 1` und gleichzeitig Kinder aus MEHREREN unterschiedlichen Zweigen vorhanden sind -> `CHOICE_CONFLICT`.
     d) **Einfacher Elementwert (`validateSimpleValue`):**
        - Falls Element einen SimpleType, BuiltIn-Typ oder `simpleContent` hat (und nicht `nillable` ohne Wert):
          - Prüfe `fixedValue`.
          - Prüfe Grunddatentypen: `integer`/`int`/`long`/`short`/`byte` (`/^[+-]?\d+$/`), `positiveInteger` (`> 0`), `nonNegativeInteger` (`>= 0`), `decimal`/`double`/`float` (`/^[+-]?(\d+(\.\d+)?|\.\d+)$/`), `boolean` (`true|false|1|0`), `date` (`/^\d{4}-\d{2}-\d{2}/`), `dateTime` (`/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}/`).
          - Prüfe alle `facets` des SimpleTypes (inkl. Basistyp-Facets):
            - `enumerations`: Wert muss enthalten sein (`FACET_ENUM`).
            - `patterns`: Jedes Pattern `p` via `new RegExp('^(?:' + p + ')$', 'u')` (mit `try/catch`-Fallback ohne `'u'`) prüfen (`FACET_PATTERN`).
            - `exactLength`, `minLength`, `maxLength` (`FACET_LENGTH`).
            - `minInclusive`, `maxInclusive`, `minExclusive`, `maxExclusive` (als `Number` vergleichen sofern numerisch) sowie `totalDigits` / `fractionDigits` (`FACET_RANGE`).

3. **XML-Import & Schema-Hydrierung (`importXmlText(xmlText)`):**
   - Parst `xmlText` per `DOMParser`. Bei `<parsererror>` gib `{ instance: null, parseError: ... }` zurück.
   - Sucht das passende globale XSD-Element für `doc.documentElement`:
     1. Exakter QName-Match `{rootDom.namespaceURI || ''}rootDom.localName` in `state.registry?.elementsByQName`.
     2. Fallback: Suche globales Element mit gleichem `localName` (hilfreich, wenn eine Beispiel-XML ohne `xmlns` geliefert wurde).
   - Rekursive Funktion `hydrateNode(domEl, schemaEl)`:
     - Baut `InstanceNode` auf (`isUnknown = !schemaEl`).
     - Prüft `xsi:type` Attribut (`domEl.getAttributeNS(XSI_NS, 'type')`): falls vorhanden, löse QName über `resolveQNameOnNode` auf und setze `xsiTypeOverride` falls Typ im Registry existiert.
     - Baut `attributes`-Liste aus `effectiveAttributes` des Typs und gleicht sie mit `domEl.attributes` ab (überspringe `xmlns`, `xmlns:*`, `xsi:*`). Im XML gesetzte Attribute erhalten `enabled: true, value: domAttr.value`. Nicht im XSD definierte Attribute im XML werden als `{ name: domAttr.localName, namespace: domAttr.namespaceURI || '', enabled: true, value: domAttr.value, schemaAttr: null, isUnknown: true }` übernommen, damit beim Import KEINE Daten verloren gehen!
     - Extrahiert direkten Textinhalt aus `TEXT_NODE` und `CDATA_SECTION_NODE`.
     - Iteriert über `domEl.children`: sucht im effektiven Compositor des Elternknotens das passende Kind-`ElementDef` (exakt nach `localName + namespace`, Fallback `localName`). Falls das gefundene `ElementDef` innerhalb eines `<xs:choice>`-Knotens liegt, setze `instanceNode.choiceSelections[choiceComp.nodeId] = branchIndex`! Nicht gefundene Kind-Elemente werden rekursiv mit `schemaEl = null` (`isUnknown: true`) hydriert.
   - Setzt bei Erfolg `state.xmlInstance = rootNode`, ruft `XsdApp.builder.renderEditor()` auf, emittiert `'instance:changed'` und gibt `{ instance: rootNode, parseError: null }` zurück.

4. **Grafischer XML-Instanzbaum (`renderInstanceSvg(rootInstance)`):**
   - Nutzt einen eigenen `svgViewport`-Controller (`instanceViewportCtrl`) für `#builder-instance-svg` / `'instance-svg-viewport'`.
   - Zeichnet den konkreten `InstanceNode`-Baum horizontal von links nach rechts:
     - Jede Knoten-Box (`w = 220, h = 58`) zeigt `<localName>`, aktive Attribute als `@k="v"`-Kurztext und bei Blattknoten den echten Wert `= "Wert"` farblich hervorgehoben!
     - Besitzt `node.uid` Validierungsfehler in `state.validationIssues`, erhält die Box einen roten Rahmen (`--clr-err`) + Fehler-Icon `!`; sonst grünen/blauen Akzent.
     - Klick auf eine Box emittiert `XsdApp.bus.emit('instance:selectNode', { uid: node.uid })` (springt direkt zum Feld im linken Editor!).

5. `renderPreviewAndValidation()` & `init()`:
   - Aktualisiert bei jedem `'instance:changed'` sofort `state.validationIssues = validateInstance(state.xmlInstance)`, schreibt den XML-Code in `#builder-xml-output`, aktualisiert `#builder-instance-svg`, aktualisiert `#validation-summary-badge` (`✓ Valide` grün vs. `N Fehler` rot) & `#validation-issues-list` (Klick auf Eintrag fokussiert den fehlerhaften Knoten!), sowie `#status-validation-state`.
   - Bindet `#chk-builder-comments`, `#builder-view-modes` (schaltet Layout zwischen Split, nur Grafik und nur XML-Code um), `#btn-copy-xml` (`navigator.clipboard.writeText`), `#btn-download-xml`, `#btn-builder-validate` und das komplette `#modal-xml-import` (Datei-Upload `#input-xml-file` füllt `#textarea-xml-import`, `#btn-confirm-xml-import` importiert & schließt Modal).

Gib vollständigen, fehlerfreien Code ohne Auslassungen aus.
````

---

## Phase 10: Globale App-Verdrahtung, Datei-Modal, Warnbanner & Selbsttest (`#slot-9-bootstrap`)

- **Aktion:** Kopiere den ausgegebenen JS-Code in `index.html` in `<script id="slot-9-bootstrap">` (ersetze `/* [PASTE_SLOT_9_BOOTSTRAP] */`).
- **Fertigstellung & Abnahme:** Lade `index.html` im Browser neu (`F5`). Die komplette App ist jetzt voll verdrahtet und sofort einsatzbereit!

````text
Implementiere das Abschlussmodul für `<script id="slot-9-bootstrap">` als IIFE `(function(XsdApp) { 'use strict'; ... })(window.XsdApp);`.
Gib NUR den reinen JavaScript-Code aus (ohne `<script>`-Tags).

Dieses Modul verbindet alle bisherigen Slots (`utils`, `loader`, `parser`, `resolver`, `inspector`, `svgViewport`, `treeView`, `umlView`, `builder`, `xmlIO`) beim Laden der Seite zu einer runden Gesamtanwendung.

Verbindliche DOM-IDs:
- Header: `#btn-upload-xsd`, `#input-xsd-files`, `#btn-load-demo`, `#btn-manage-files`, `#btn-clear-all`, `#btn-theme-toggle`, `#banner-warnings`
- Haupt-Tabs: `#tab-main-tree`, `#tab-main-uml`, `#tab-main-builder`, `#panel-main-diagram`, `#panel-main-builder`
- Diagramm-Toolbar: `#diagram-toolbar`, `#btn-zoom-in`, `#btn-zoom-out`, `#btn-zoom-fit`, `#btn-expand-all`, `#btn-collapse-all`, `#uml-depth-select`, `#btn-export-svg`, `#btn-start-xml-from-selected`
- Datei-Modal: `#modal-files`, `#files-table-body`, `#missing-imports-list`, `#btn-modal-files-add`, `#btn-modal-files-close`
- Statusbar: `#status-files-count`, `#status-objects-count`, `#status-validation-state`, `#status-message`

Implementiere `XsdApp.app = { init, switchMainTab, renderWarningsBanner, renderFilesModal, runSelfCheck }` vollständig und starte `XsdApp.app.init()` sicher bei `DOMContentLoaded` (bzw. sofort falls `document.readyState !== 'loading'`):

1. `runSelfCheck()`:
   - Prüft, ob alle erwarteten Teilmodule (`utils.uid`, `loader.loadFileList`, `parser.parseXsdDocument`, `resolver.buildRegistry`, `inspector.init`, `svgViewport.createController`, `treeView.render`, `umlView.render`, `builder.init`, `xmlIO.init`) als Funktionen vorhanden sind.
   - Gibt `{ ok, missingModules }` zurück und zeigt bei fehlenden Slots eine klare Meldung in `#banner-warnings` (extrem hilfreich beim Zusammensetzen per Copy & Paste!).

2. `switchMainTab(tabName)` (`'tree' | 'uml' | 'builder'`):
   - Setzt `state.activeMainTab = tabName`.
   - Aktualisiert `active`-Klasse auf `#tab-main-tree`, `#tab-main-uml`, `#tab-main-builder`.
   - Schaltet Sichtbarkeit (`hidden`) von `#panel-main-diagram` vs. `#panel-main-builder`.
   - Blendet innerhalb von `#diagram-toolbar` kontextsensitiv `#btn-expand-all` / `#btn-collapse-all` (nur bei `'tree'`) bzw. `#uml-depth-select` (nur bei `'uml'`) ein/aus.
   - Triggert das passende Rendering (`treeView.render(state.selectedId)` bei `'tree'`, `umlView.render(state.selectedId, state.umlDepth)` bei `'uml'`, bzw. `builder.renderEditor()` + `xmlIO.renderPreviewAndValidation()` bei `'builder'`).
   - Emittiert `XsdApp.bus.emit('ui:mainTabChanged', tabName)`.

3. `renderWarningsBanner()` & `renderFilesModal()`:
   - Prüft alle `state.files` auf `parseError` sowie `state.registry?.unresolvedImports` und `state.registry?.unresolvedRefs`.
   - Zeigt in `#banner-warnings` (falls Probleme vorliegen) eine präzise Zusammenfassung, z. B.:
     *"⚠ 1 importierte XSD-Datei fehlt noch: `party.xsd` (Namespace `urn:example:party`, benötigt von `order.xsd`) – [Jetzt Datei hinzufügen]"*.
   - Befüllt `#files-table-body` im `#modal-files` mit Dateiname, `targetNamespace`, Größe in KB, Anzahl geparster Definitionen, Parse-Status und einem `[Entfernen]`-Button pro Datei (`XsdApp.loader.removeFile(name)`), sowie `#missing-imports-list` mit allen noch offenen `<xs:import>`/`<xs:include>`-Verweisen.

4. Vollständige Event- & Button-Verdrahtung in `init()`:
   - Führt zuerst `runSelfCheck()` aus, ruft `loader.initDragAndDrop?.()`, `inspector.init()`, `treeView.init()`, `umlView.init()`, `builder.init()`, `xmlIO.init()` auf.
   - Header-Buttons:
     - `#btn-upload-xsd` & `#btn-modal-files-add` -> klicken `#input-xsd-files` (`change` übergibt `e.target.files` an `loader.loadFileList` und setzt `input.value = ''` zurück).
     - `#btn-load-demo` (und ein evtl. Demo-Button in `#diagram-empty-state`) -> `loader.loadDemoSchemas()`.
     - `#btn-manage-files` -> `renderFilesModal()` + `#modal-files.hidden = false`; `#btn-modal-files-close` schließt Modal.
     - `#btn-clear-all` -> Sicherheitsabfrage `confirm(...)` falls Dateien geladen, dann `loader.clearAll()`.
     - `#btn-theme-toggle` -> schaltet `document.documentElement.dataset.theme` zwischen `'dark'` und `'light'` um.
   - Diagramm-Toolbar:
     - `#btn-zoom-in` -> `XsdApp.svgViewport.mainCtrl?.zoomIn()`
     - `#btn-zoom-out` -> `XsdApp.svgViewport.mainCtrl?.zoomOut()`
     - `#btn-zoom-fit` -> `XsdApp.svgViewport.mainCtrl?.fitToScreen()`
     - `#btn-expand-all` -> `XsdApp.treeView.expandAll(3)`
     - `#btn-collapse-all` -> `XsdApp.treeView.collapseAll()`
     - `#uml-depth-select` (`change`) -> setzt `state.umlDepth = parseInt(val, 10)` und ruft `XsdApp.umlView.render(state.selectedId, state.umlDepth)`.
     - `#btn-export-svg` -> `XsdApp.svgViewport.mainCtrl?.exportSvg((state.activeMainTab === 'uml' ? 'xsd-uml-' : 'xsd-tree-') + Date.now() + '.svg')`.
     - `#btn-start-xml-from-selected` -> falls `state.selectedId` gesetzt: `XsdApp.builder.startFromObject(state.selectedId, true)` und `switchMainTab('builder')`.
   - Statusleiste & Bus-Listener:
     - Aktualisiert bei `'schemas:changed'` `#status-files-count`, `#status-objects-count`, `renderWarningsBanner()`, `renderFilesModal()` und triggert das aktive Haupt-Panel.
     - Aktualisiert bei `'status:notify'` `#status-message` farblich passend zu `level`.
   - Tastaturkürzel:
     - `Alt + ArrowLeft` -> `inspector.goBack()`, `Alt + ArrowRight` -> `inspector.goForward()`.
     - `Escape` -> schließt offene Modals (`#modal-files`, `#modal-xml-import`).
     - `/` (wenn kein Input/Textarea fokussiert ist) -> fokussiert `#explorer-search`.

Gib vollständigen, sauberen JavaScript-Code ohne Auslassungen aus.
````

---

## Kurze Fehlerbehebungs-Checkliste nach Phase 10

Falls beim ersten Öffnen in der geschützten Umgebung eine Kleinigkeit auffällt:
1. **Konsole prüfen (`F12` → Console):** Führe `XsdApp.app.runSelfCheck()` aus. Wenn `ok: true` und `missingModules: []` erscheint, wurden alle 9 Slots fehlerfrei eingefügt.
2. **Einzelnen Slot reparieren:** Falls in einem bestimmten Bereich (z. B. UML-Ansicht) ein Tippfehler von `gemma4:31b` auftritt, kopiere einfach die Konsolen-Fehlermeldung in den Chat von genau dieser Phase und ersetze ausschließlich den entsprechenden `<script id="slot-...">`-Block in `index.html`. Alle anderen 8 Module bleiben davon unberührt!
