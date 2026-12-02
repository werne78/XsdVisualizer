# Synthetisches Multi-XSD- & XML-Testpaket zur Funktionsabnahme

Bevor in der geschützten Umgebung komplexe Produktiv-XSDs geladen werden, lässt sich die von `gemma4:31b` gebaute `index.html` mit diesen **drei aufeinander aufbauenden Test-XSDs** und **zwei Test-XML-Dateien** in wenigen Minuten auf Herz und Nieren prüfen.

### Welche Spezialfälle dieses Testpaket gezielt prüft:
1. **Unterschiedliche XSD-Präfixe:** `common.xsd` nutzt absichtlich `xsd:`, während `party.xsd` und `order.xsd` `xs:` nutzen (prüft präfix-unabhängiges Parsing über `localName`).
2. **Dateiübergreifende `<xs:import>`-Ketten** über drei Namespaces (`urn:test:common`, `urn:test:party`, `urn:test:order`) inkl. Test des Warnbanners, wenn man zunächst nur `order.xsd` allein lädt.
3. **Vererbung (`complexContent/extension`) & Polymorphie (`xsi:type`):** `CorporateCustomerType` und `PrivateCustomerType` erweitern den abstrakten `PartyBaseType`.
4. **Endlos-Rekursionsschutz:** `CorporateCustomerType` enthält ein optionales Feld `ParentCompany` vom selben Typ `CorporateCustomerType`.
5. **Anonyme Inline-Typen & `simpleContent`:** `Items` (anonymer `complexType`) und `UnitPrice` (`simpleContent` mit Pflichtattribut `@currency`).
6. **`attributeGroup`, `fixed`-/Pflicht-Attribute, `xs:choice`, `0..*`-Wiederholungen, Enums mit Doku & Regex-Patterns.**
7. **XML-Import & Validator:** Eine komplett valide Beispiel-XML (0 Fehler) und eine gezielt fehlerhafte Beispiel-XML (6 verschiedene XSD-Regelverstöße + Erhalt unbekannter XML-Tags).

---

## 1. Datei `common.xsd`

Speichern als `common.xsd`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsd:schema xmlns:xsd="http://www.w3.org/2001/XMLSchema"
            xmlns:cmn="urn:test:common"
            targetNamespace="urn:test:common"
            elementFormDefault="qualified"
            attributeFormDefault="unqualified">

  <xsd:annotation>
    <xsd:documentation xml:lang="de">Gemeinsame Basisdatentypen, Adressen und Prüfattribute.</xsd:documentation>
  </xsd:annotation>

  <xsd:simpleType name="CurrencyCodeType">
    <xsd:annotation>
      <xsd:documentation xml:lang="de">Dreistelliger ISO-4217 Währungscode.</xsd:documentation>
    </xsd:annotation>
    <xsd:restriction base="xsd:string">
      <xsd:enumeration value="EUR">
        <xsd:annotation><xsd:documentation>Euro (Europäische Wirtschafts- und Währungsunion)</xsd:documentation></xsd:annotation>
      </xsd:enumeration>
      <xsd:enumeration value="USD">
        <xsd:annotation><xsd:documentation>US-Dollar</xsd:documentation></xsd:annotation>
      </xsd:enumeration>
      <xsd:enumeration value="CHF">
        <xsd:annotation><xsd:documentation>Schweizer Franken</xsd:documentation></xsd:annotation>
      </xsd:enumeration>
    </xsd:restriction>
  </xsd:simpleType>

  <xsd:simpleType name="PostalCodeType">
    <xsd:annotation>
      <xsd:documentation xml:lang="de">Fünfstellige Postleitzahl (nur Ziffern).</xsd:documentation>
    </xsd:annotation>
    <xsd:restriction base="xsd:string">
      <xsd:pattern value="[0-9]{5}"/>
    </xsd:restriction>
  </xsd:simpleType>

  <xsd:simpleType name="PositiveAmountType">
    <xsd:annotation>
      <xsd:documentation xml:lang="de">Positiver Geldbetrag mit maximal 2 Nachkommastellen.</xsd:documentation>
    </xsd:annotation>
    <xsd:restriction base="xsd:decimal">
      <xsd:minExclusive value="0"/>
      <xsd:fractionDigits value="2"/>
    </xsd:restriction>
  </xsd:simpleType>

  <xsd:attributeGroup name="AuditMetadataGroup">
    <xsd:annotation>
      <xsd:documentation xml:lang="de">Technische Metadaten zur Nachvollziehbarkeit eines Dokuments.</xsd:documentation>
    </xsd:annotation>
    <xsd:attribute name="createdAt" type="xsd:dateTime" use="required">
      <xsd:annotation><xsd:documentation>Zeitpunkt der Belegerstellung (ISO-8601).</xsd:documentation></xsd:annotation>
    </xsd:attribute>
    <xsd:attribute name="schemaVersion" type="xsd:string" fixed="2.1">
      <xsd:annotation><xsd:documentation>Feste Version des Nachrichtenformats.</xsd:documentation></xsd:annotation>
    </xsd:attribute>
    <xsd:attribute name="correlationId" type="xsd:string" use="optional">
      <xsd:annotation><xsd:documentation>Optionale Prozess-Korrelations-ID.</xsd:documentation></xsd:annotation>
    </xsd:attribute>
  </xsd:attributeGroup>

  <xsd:complexType name="AddressType">
    <xsd:annotation>
      <xsd:documentation xml:lang="de">Postanschrift eines Geschäftspartners oder Lieferorts.</xsd:documentation>
    </xsd:annotation>
    <xsd:sequence>
      <xsd:element name="Street" type="xsd:string">
        <xsd:annotation><xsd:documentation>Straße und Hausnummer.</xsd:documentation></xsd:annotation>
      </xsd:element>
      <xsd:element name="AddressLine2" type="xsd:string" minOccurs="0">
        <xsd:annotation><xsd:documentation>Optionaler Adresszusatz (Gebäude, Etage, Postfach).</xsd:documentation></xsd:annotation>
      </xsd:element>
      <xsd:element name="PostalCode" type="cmn:PostalCodeType"/>
      <xsd:element name="City" type="xsd:string"/>
      <xsd:element name="CountryCode" default="DE">
        <xsd:simpleType>
          <xsd:restriction base="xsd:string">
            <xsd:pattern value="[A-Z]{2}"/>
          </xsd:restriction>
        </xsd:simpleType>
      </xsd:element>
    </xsd:sequence>
  </xsd:complexType>

</xsd:schema>
```

---

## 2. Datei `party.xsd`

Speichern als `party.xsd`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           xmlns:pty="urn:test:party"
           xmlns:cmn="urn:test:common"
           targetNamespace="urn:test:party"
           elementFormDefault="qualified">

  <xs:import namespace="urn:test:common" schemaLocation="common.xsd"/>

  <xs:annotation>
    <xs:documentation xml:lang="de">Geschäftspartner-Stammdaten (abstrakter Basistyp + Firmen- und Privatkunden).</xs:documentation>
  </xs:annotation>

  <xs:complexType name="PartyBaseType" abstract="true">
    <xs:annotation>
      <xs:documentation xml:lang="de">Abstrakter Basistyp für alle Geschäftspartner.</xs:documentation>
    </xs:annotation>
    <xs:sequence>
      <xs:element name="DisplayName" type="xs:string">
        <xs:annotation><xs:documentation>Anzeigename oder Firmenbezeichnung.</xs:documentation></xs:annotation>
      </xs:element>
      <xs:element name="BillingAddress" type="cmn:AddressType"/>
      <xs:element name="ContactEmail" type="xs:string" minOccurs="0"/>
    </xs:sequence>
    <xs:attribute name="partyId" type="xs:string" use="required">
      <xs:annotation><xs:documentation>Eindeutige Partnernummer im Quellsystem.</xs:documentation></xs:annotation>
    </xs:attribute>
  </xs:complexType>

  <xs:complexType name="CorporateCustomerType">
    <xs:annotation>
      <xs:documentation xml:lang="de">Geschäftskunde (juristische Person) inkl. USt-IdNr. und optionalem Mutterkonzern.</xs:documentation>
    </xs:annotation>
    <xs:complexContent>
      <xs:extension base="pty:PartyBaseType">
        <xs:sequence>
          <xs:element name="VatNumber">
            <xs:annotation><xs:documentation>Umsatzsteuer-Identifikationsnummer (z. B. DE123456789).</xs:documentation></xs:annotation>
            <xs:simpleType>
              <xs:restriction base="xs:string">
                <xs:pattern value="[A-Z]{2}[0-9A-Z]{8,12}"/>
              </xs:restriction>
            </xs:simpleType>
          </xs:element>
          <!-- Selbstreferenz zum Testen des Rekursionsschutzes in Baum, UML und XML-Baukasten -->
          <xs:element name="ParentCompany" type="pty:CorporateCustomerType" minOccurs="0">
            <xs:annotation><xs:documentation>Übergeordnete Konzerngesellschaft (rekursive Struktur).</xs:documentation></xs:annotation>
          </xs:element>
        </xs:sequence>
      </xs:extension>
    </xs:complexContent>
  </xs:complexType>

  <xs:complexType name="PrivateCustomerType">
    <xs:annotation>
      <xs:documentation xml:lang="de">Privatkunde (natürliche Person) mit Geburtsdatum.</xs:documentation>
    </xs:annotation>
    <xs:complexContent>
      <xs:extension base="pty:PartyBaseType">
        <xs:sequence>
          <xs:element name="BirthDate" type="xs:date"/>
        </xs:sequence>
      </xs:extension>
    </xs:complexContent>
  </xs:complexType>

  <xs:element name="Customer" type="pty:PartyBaseType">
    <xs:annotation>
      <xs:documentation xml:lang="de">Eigenständiges Geschäftspartner-Dokument.</xs:documentation>
    </xs:annotation>
  </xs:element>

</xs:schema>
```

---

## 3. Datei `order.xsd`

Speichern als `order.xsd`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           xmlns:ord="urn:test:order"
           xmlns:pty="urn:test:party"
           xmlns:cmn="urn:test:common"
           targetNamespace="urn:test:order"
           elementFormDefault="qualified">

  <xs:import namespace="urn:test:common" schemaLocation="common.xsd"/>
  <xs:import namespace="urn:test:party" schemaLocation="party.xsd"/>

  <xs:annotation>
    <xs:documentation xml:lang="de">Kaufbestellungs-Schema mit Positionen, Preisen und Zahlungs-Choice.</xs:documentation>
    <xs:appinfo>Domain: Procurement | Owner: Core-Architecture</xs:appinfo>
  </xs:annotation>

  <xs:complexType name="MoneyAmountType">
    <xs:annotation>
      <xs:documentation xml:lang="de">Geldbetrag mit verpflichtender Währungsangabe (simpleContent).</xs:documentation>
    </xs:annotation>
    <xs:simpleContent>
      <xs:extension base="cmn:PositiveAmountType">
        <xs:attribute name="currency" type="cmn:CurrencyCodeType" use="required"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>

  <xs:complexType name="LineItemType">
    <xs:annotation>
      <xs:documentation xml:lang="de">Einzelne Bestellposition.</xs:documentation>
    </xs:annotation>
    <xs:sequence>
      <xs:element name="Sku" type="xs:string">
        <xs:annotation><xs:documentation>Artikelnummer.</xs:documentation></xs:annotation>
      </xs:element>
      <xs:element name="Title" type="xs:string"/>
      <xs:element name="Quantity" type="xs:positiveInteger" default="1"/>
      <xs:element name="UnitPrice" type="ord:MoneyAmountType"/>
    </xs:sequence>
    <xs:attribute name="lineNo" type="xs:positiveInteger" use="required"/>
  </xs:complexType>

  <xs:complexType name="PurchaseOrderType">
    <xs:annotation>
      <xs:documentation xml:lang="de">Vollständiger Bestellbeleg eines Kunden.</xs:documentation>
      <xs:appinfo>Rule-ID: PO-2026-01</xs:appinfo>
    </xs:annotation>
    <xs:sequence>
      <xs:element name="OrderNumber">
        <xs:annotation><xs:documentation>Format: PO- gefolgt von 6 Ziffern.</xs:documentation></xs:annotation>
        <xs:simpleType>
          <xs:restriction base="xs:string">
            <xs:pattern value="PO-[0-9]{6}"/>
          </xs:restriction>
        </xs:simpleType>
      </xs:element>
      <xs:element name="OrderDate" type="xs:date"/>
      <xs:element name="Buyer" type="pty:PartyBaseType">
        <xs:annotation><xs:documentation>Käufer (im XML über xsi:type als Corporate- oder PrivateCustomer konkretisieren).</xs:documentation></xs:annotation>
      </xs:element>
      <xs:element name="ShipToAddress" type="cmn:AddressType" minOccurs="0">
        <xs:annotation><xs:documentation>Abweichende Lieferanschrift (optional).</xs:documentation></xs:annotation>
      </xs:element>
      <xs:element name="Items">
        <xs:annotation><xs:documentation>Container für mindestens eine Bestellposition (anonymer ComplexType).</xs:documentation></xs:annotation>
        <xs:complexType>
          <xs:sequence>
            <xs:element name="LineItem" type="ord:LineItemType" minOccurs="1" maxOccurs="unbounded"/>
          </xs:sequence>
        </xs:complexType>
      </xs:element>
      <xs:choice>
        <xs:annotation><xs:documentation>Entweder Kauf auf Rechnung ODER SEPA-Lastschrift.</xs:documentation></xs:annotation>
        <xs:element name="InvoicePayment">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="PaymentTermDays" type="xs:positiveInteger" default="30"/>
              <xs:element name="CostCenter" type="xs:string" minOccurs="0"/>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
        <xs:element name="DirectDebitPayment">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="Iban">
                <xs:simpleType>
                  <xs:restriction base="xs:string">
                    <xs:pattern value="[A-Z]{2}[0-9]{2}[A-Z0-9]{11,30}"/>
                  </xs:restriction>
                </xs:simpleType>
              </xs:element>
              <xs:element name="MandateReference" type="xs:string"/>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
      </xs:choice>
      <xs:element name="CustomerNote" type="xs:string" minOccurs="0" maxOccurs="3"/>
    </xs:sequence>
    <xs:attribute name="priority" use="optional" default="NORMAL">
      <xs:simpleType>
        <xs:restriction base="xs:string">
          <xs:enumeration value="LOW"/>
          <xs:enumeration value="NORMAL"/>
          <xs:enumeration value="HIGH"/>
        </xs:restriction>
      </xs:simpleType>
    </xs:attribute>
    <xs:attributeGroup ref="cmn:AuditMetadataGroup"/>
  </xs:complexType>

  <xs:element name="PurchaseOrder" type="ord:PurchaseOrderType">
    <xs:annotation>
      <xs:documentation xml:lang="de">Wurzelelement einer elektronischen Kaufbestellung.</xs:documentation>
    </xs:annotation>
  </xs:element>

</xs:schema>
```

---

## 4. Gültige Test-Instanz `valid-order.xml` (Soll-Ergebnis: 0 Fehler)

Speichern als `valid-order.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ord:PurchaseOrder xmlns:ord="urn:test:order"
                   xmlns:pty="urn:test:party"
                   xmlns:cmn="urn:test:common"
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                   createdAt="2026-11-30T14:20:00Z"
                   schemaVersion="2.1"
                   priority="HIGH">
  <ord:OrderNumber>PO-104920</ord:OrderNumber>
  <ord:OrderDate>2026-11-30</ord:OrderDate>
  <ord:Buyer xsi:type="pty:CorporateCustomerType" partyId="CUST-8841">
    <pty:DisplayName>Nordlicht Maschinenbau GmbH</pty:DisplayName>
    <pty:BillingAddress>
      <cmn:Street>Industriering 42</cmn:Street>
      <cmn:PostalCode>20457</cmn:PostalCode>
      <cmn:City>Hamburg</cmn:City>
      <cmn:CountryCode>DE</cmn:CountryCode>
    </pty:BillingAddress>
    <pty:VatNumber>DE298471029</pty:VatNumber>
  </ord:Buyer>
  <ord:Items>
    <ord:LineItem lineNo="1">
      <ord:Sku>SENS-900</ord:Sku>
      <ord:Title>Optischer Präzisionssensor</ord:Title>
      <ord:Quantity>4</ord:Quantity>
      <ord:UnitPrice currency="EUR">249.50</ord:UnitPrice>
    </ord:LineItem>
    <ord:LineItem lineNo="2">
      <ord:Sku>CBL-15M</ord:Sku>
      <ord:Title>Industriekabel geschirmt 15m</ord:Title>
      <ord:Quantity>4</ord:Quantity>
      <ord:UnitPrice currency="EUR">34.90</ord:UnitPrice>
    </ord:LineItem>
  </ord:Items>
  <ord:DirectDebitPayment>
    <ord:Iban>DE89370400440532013000</ord:Iban>
    <ord:MandateReference>MNDT-2026-8841</ord:MandateReference>
  </ord:DirectDebitPayment>
  <ord:CustomerNote>Bitte Lieferung an Tor 3 ankündigen.</ord:CustomerNote>
</ord:PurchaseOrder>
```

---

## 5. Absichtlich fehlerhafte Test-Instanz `invalid-order.xml` (Prüft Validator & Fehlertoleranz)

Speichern als `invalid-order.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ord:PurchaseOrder xmlns:ord="urn:test:order"
                   xmlns:pty="urn:test:party"
                   xmlns:cmn="urn:test:common"
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                   schemaVersion="9.9">
  <ord:OrderNumber>INVALID-12</ord:OrderNumber>
  <ord:OrderDate>2026-11-30</ord:OrderDate>
  <ord:Buyer xsi:type="pty:PrivateCustomerType" partyId="CUST-002">
    <pty:DisplayName>Max Mustermann</pty:DisplayName>
    <pty:BillingAddress>
      <cmn:Street>Hauptstr. 1</cmn:Street>
      <cmn:PostalCode>12A</cmn:PostalCode>
      <cmn:City>Berlin</cmn:City>
      <cmn:CountryCode>DE</cmn:CountryCode>
    </pty:BillingAddress>
    <pty:BirthDate>kein-datum</pty:BirthDate>
  </ord:Buyer>
  <ord:Items>
    <ord:LineItem lineNo="1">
      <ord:Sku>X-1</ord:Sku>
      <ord:Title>Testartikel</ord:Title>
      <ord:Quantity>2</ord:Quantity>
      <ord:UnitPrice currency="JPY">-15.999</ord:UnitPrice>
    </ord:LineItem>
  </ord:Items>
  <ord:InvoicePayment>
    <ord:PaymentTermDays>14</ord:PaymentTermDays>
  </ord:InvoicePayment>
  <ord:DirectDebitPayment>
    <ord:Iban>DE89370400440532013000</ord:Iban>
    <ord:MandateReference>M-1</ord:MandateReference>
  </ord:DirectDebitPayment>
  <ord:UnbekanntesZusatzfeld>Darf beim Import nicht verloren gehen!</ord:UnbekanntesZusatzfeld>
</ord:PurchaseOrder>
```

**Erwartete Meldungen beim Import von `invalid-order.xml`:**
1. Pflichtattribut `@createdAt` fehlt auf `PurchaseOrder`.
2. `@schemaVersion="9.9"` verletzt `fixed="2.1"`.
3. `OrderNumber` (`"INVALID-12"`) verletzt Pattern `PO-[0-9]{6}`.
4. `PostalCode` (`"12A"`) verletzt Pattern `[0-9]{5}` und `BirthDate` (`"kein-datum"`) ist kein gültiges `xs:date`.
5. `UnitPrice`: `@currency="JPY"` ist nicht in der Aufzählung (`EUR`, `USD`, `CHF`) und `-15.999` verletzt `minExclusive="0"` sowie `fractionDigits="2"`.
6. `<xs:choice>`-Konflikt (`InvoicePayment` und `DirectDebitPayment` gleichzeitig belegt) sowie `UNKNOWN_ELEMENT` für `<ord:UnbekanntesZusatzfeld>` (bleibt im Editor sichtbar und kann dort mit einem Klick gelöscht werden!).

---

## 6. 3-Minuten-Abnahmeprotokoll nach dem Zusammenbau

1. **Warnbanner für fehlende Imports testen:** Ziehe zuerst **nur `order.xsd`** in das Browserfenster -> Oben muss sofort der Hinweis erscheinen, dass `common.xsd` und `party.xsd` noch fehlen.
2. **Nachladen testen:** Ziehe `common.xsd` und `party.xsd` hinterher -> Das Warnbanner verschwindet, in der Fußleiste stehen 3 geladene Dateien.
3. **Strukturbaum & Rekursionsschutz prüfen:** Klicke links auf `CorporateCustomerType` -> Geerbte Felder aus `PartyBaseType` (`DisplayName`, `BillingAddress`, `@partyId`) + eigene Felder (`VatNumber`, `ParentCompany` mit `↻ Rekursiv`-Schutz) sind sichtbar.
4. **UML-Abhängigkeitsgraph prüfen:** Schalte oben auf den Tab **UML-Graph** um -> `AddressType` anklicken zeigt links sowohl `PartyBaseType` als auch `PurchaseOrderType` als Verwender (*„Wo verwendet?“*).
5. **Rechten Inspektor prüfen:** Wähle `CurrencyCodeType` -> Tab *Attribute & Facets* zeigt `EUR`, `USD`, `CHF` inklusive der jeweiligen deutschen Erläuterungstexte.
6. **Eigenes XML anlegen:** Wähle `PurchaseOrder` -> Klicke *„Im XML-Baukasten öffnen“* -> Schalte bei `Buyer` den `xsi:type` auf `CorporateCustomerType`, wechsle den Zahlungs-`Choice`-Zweig, klone `LineItem` auf 2 Positionen und prüfe Live-XML + grafischen Instanzbaum.
7. **XML-Import & Reparatur testen:** Importiere erst `valid-order.xml` (Status grün: 0 Fehler), danach `invalid-order.xml` -> Klicke in der Fehlerliste unten auf einen Fehler und prüfe, dass der Editor direkt zum betroffenen Feld springt!
