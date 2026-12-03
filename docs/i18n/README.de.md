<div align="center">

<img src="../media/logo.png" alt="" height="64" />

# Spatial Map: Software für Indoor-Karten und digitale Zwillinge

[English](../../README.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [中文](README.zh-CN.md) · [العربية](README.ar.md)

**Machen Sie aus CAD-, DWG- und PDF-Grundrissen live 3D-Indoor-Karten und digitale Zwillinge.**
Bilden Sie Lager, Krankenhäuser, Einkaufszentren, Fabriken und Campus Etage für
Etage ab und verbinden Sie Live-Daten aus RTLS, RFID, BLE und IoT-Sensoren, Ihrem
WMS oder ERP oder jeder Tabelle, jedem Webhook und jeder API. Verfolgen Sie alles
auf der Karte mit Heatmaps, Alarmen, Navigation Schritt für Schritt, Dashboards
und Berichten.

[**Kostenlose Testversion starten**](https://spatialmap.io) ·
[**Live-Demos**](https://spatialmap.io/showcase) ·
[**Preise**](https://spatialmap.io/pricing) ·
[**Dokumentation**](https://spatialmap.io/docs) ·
[Kontakt](https://spatialmap.io/contact)

<a href="../media/spatial-map-overview.mp4"><img src="../media/showcase/platform.jpg" alt="Spatial Map: eine Live-3D-Karte für jedes Gebäude, Etagen gestapelt mit Live-Daten" width="100%" /></a>

▶ [**Die 90-Sekunden-Übersicht ansehen**](../media/spatial-map-overview.mp4)

</div>

---

> **Spatial Map ist ein kommerzielles Produkt: in der Cloud unter [spatialmap.io](https://spatialmap.io) oder als Business-&-Services-Projekt auf Ihren eigenen Servern installiert.**
> Der Quellcode wird nicht veröffentlicht. Frühere Open-Source-Versionen werden
> nicht mehr angeboten, gepflegt oder unterstützt. Dieses Repository enthält die
> Produktübersicht, Screenshots und Videos.

---

## Galerie

Eine App für jede Art von Gebäude. Jedes Bild ist ein in Spatial Map erstellter Standort: Etagen über dem echten Grundriss gezeichnet, mit Live-Daten darüber. Öffnen Sie die [Live-Demos](https://spatialmap.io/showcase), um sie in Ihrem Browser zu erkunden.

| | |
|---|---|
| <img src="../media/showcase/warehouse.jpg" alt="Lager: Regale, Bestand, Personen und Sicherheit auf einer Live-Karte" /> **Lager**: Regale, Bestand, Personen und Sicherheit | <img src="../media/showcase/hospital.jpg" alt="Krankenhaus: Betten, Geräte, Personen und Sicherheit auf einer Live-Karte" /> **Krankenhäuser**: Betten, Geräte, Personal und Sicherheit |
| <img src="../media/showcase/inventory.jpg" alt="Bestand: jede Palette, live" /> **Bestand**: jedes Regal, jeder Karton, jedes Tor und jeder Stapler | <img src="../media/showcase/asset-management.jpg" alt="Anlagenverwaltung: wissen, wo jede Anlage ist" /> **Anlagenverwaltung**: Tags, Lesegeräte und Anlagen über mehrere Etagen |
| <img src="../media/showcase/cold-chain.jpg" alt="Kühlkette: jede Charge im Sollbereich halten" /> **Kühlkette**: Zonen, Türen und Temperaturalarme | <img src="../media/showcase/logistics.jpg" alt="Logistik: Fracht pünktlich bewegen" /> **Logistik**: Tore, Hof, Rampen und Paletten |
| <img src="../media/showcase/supply-chain.jpg" alt="Lieferkette: jede Linie versorgt halten" /> **Fertigung und Lieferkette**: Rampen, Lager, Linien und WIP | <img src="../media/showcase/anti-theft.jpg" alt="Diebstahlschutz: Schwund an der Tür stoppen" /> **Diebstahlschutz**: RFID-Tags, Schleusen, Kameras und Alarme |
| <img src="../media/showcase/venue.jpg" alt="Veranstaltungsorte: jeden Besucherstrom in Bewegung halten" /> **Veranstaltungsorte und Stadien**: Hallen, Eingänge, Schlangen und Ausrüstung | <img src="../media/showcase/museum.jpg" alt="Museen: Besucher, Sammlungen, Sicherheit und Schutz" /> **Museen**: Besucher, Sammlungen und Sicherheit |
| <img src="../media/showcase/retail.jpg" alt="Handel: Kunden, Regale, Personal und Sicherheit" /> **Handel und Supermärkte**: Kunden, Regale und Personal | <img src="../media/showcase/navigation.jpg" alt="Indoor-Navigation Schritt für Schritt" /> **Indoor-Navigation**: Schritt für Schritt, über Etagen hinweg |

---

## Funktionen

### Vom Grundriss zur Live-Indoor-Karte

| | |
|---|---|
| <img src="../media/showcase/museum.jpg" alt="Mehrstöckiges Gebäude über seinen Grundrissen gezeichnet" width="420" /> | **Jeden Grundriss importieren**: PDF, DWG (AutoCAD) oder Bild, auf einer echten Karte platziert und mit einem **Kalibrierungs**-Werkzeug skaliert (eine bekannte Länge messen). **AI Map** entwirft Wände, Räume und Türen aus dem Plan, die Sie prüfen können. Zeichnen Sie Wände, die **sauber an Ecken anschließen**, Flächen, Türen, Treppen, Aufzüge und Rolltreppen, **Regale mit Fächern** (gerade oder **entlang eines Pfads gebogen**), Marker, Beschriftungen und 3D-Modelle. Ein **Messwerkzeug**, **eingetippte Längen** (`3.5`, `350cm`, `12'6`) und eine Winkelsperre sorgen für CAD-Genauigkeit. |
| <img src="../media/multi-floor.webp" alt="Jede Etage maßstabsgetreu modelliert" width="420" /> | **Mehrstöckige Gebäude in 3D**: jede Etage in ihrer echten Höhe gestapelt, mit Referenzansichten pro Etage, Massenbearbeitung, Rückgängig/Wiederholen, Tastenkürzeln und **Export** als GeoJSON, CSV, XLSX und **3D `.glb`**. |
| <img src="../media/building-3d.webp" alt="Jedes Gebäude in 3D mit Live-Markern" width="420" /> | **Live-3D-Ansicht und digitaler Zwilling**: jede Etage, jedes Regal, Fach, jede Fläche und jedes 3D-Modell auf einer echten Karte, Live-Daten nach Ihren eigenen Regeln eingefärbt und beschriftet. Der **Fokusmodus** blendet nur aus, was dem angeklickten Element im Weg ist. Teilen Sie schreibgeschützte Links mit ausgewählten Etagen, Ebenen und Filtern. |

### Live-Daten: RTLS, RFID, BLE, IoT, WMS und ERP

<img src="../media/showcase/integrations.jpg" alt="Ihre RFID-, Sensor- und ERP-Daten auf einer Live-Karte" width="100%" />

| | |
|---|---|
| <img src="../media/playback.webp" alt="Jeden Moment wiedergeben, Lesegerät für Lesegerät" width="420" /> | **Datenverknüpfungen**: Zeilen aus Tabellen, REST-APIs, Webhooks, Dateien oder Live-WebSocket-Streams per Name, Code oder Koordinaten mit Formen verbinden. RTLS-Positionen, RFID-Lesungen, BLE-Tags, Sensorwerte und WMS-/ERP-Datensätze kommen auf demselben Weg. Die **Verlaufswiedergabe** zeigt jeden Moment erneut. |
| <img src="../media/alerts.webp" alt="Jeder Alarm am richtigen Ort" width="420" /> | **Alarme**: Regeln für jede Tabelle (eine über eine Dauer anhaltende Bedingung, ein veralteter Wert oder eine Anzahl), auf dem Server geprüft, auf der Karte verortet, mit Glocke und Signalton. |
| <img src="../media/reports.webp" alt="Integrierte Berichte" width="420" /> | **Berichte und Dashboards**: ein Berichtsgenerator mit KPIs, Diagrammen, Tabellen und Betrachterfiltern, ein **Master-Bericht** pro Standort, fertige Berichte, Vollkarten-Layouts, **Heatmaps**, die an Wänden enden, **Punkt-Clustering** und **öffentliche Links zu einem einzelnen Bericht**. |

### Wegfindung

| | |
|---|---|
| <img src="../media/navigation.webp" alt="Indoor-Navigation Schritt für Schritt" width="420" /> | **Indoor-Navigation Schritt für Schritt**: Routen folgen den Fluren des Gebäudes, führen durch Türen und **wechseln die Etage** über Treppen und Aufzüge, mit Anweisungen für jeden Schritt. |

### Außerdem

- **Arbeitsbereiche, Mitglieder und eigene Rollen**: integrierte Rollen plus Ihre
  eigenen Berechtigungssätze; Betrachter haben auch in der API nur Lesezugriff,
  nicht nur in der Oberfläche.
- **Tabellen** mit CSV-/XLSX-Import, REST-API und Zugriffstokens pro Tabelle,
  Abfragequellen und Zeilenverlauf.
- **Lösungen** bündeln Standorte, Berichte und Daten (zum Beispiel „Diebstahlschutz“).
- **Sechs Sprachen** (Englisch, Spanisch, Französisch, Deutsch, Chinesisch, Arabisch mit RTL),
  helles/dunkles Design und 46 Farbpaletten.

---

## Einsatzbereiche

| | |
|---|---|
| **Lager und Logistik (WMS)** | Regale und Fächer nach Bestand eingefärbt, Kommissionierwege, Rampentore, Stapler und Kommissionierer auf der Karte, Dashboards für Wareneingang / Warenausgang |
| **Krankenhäuser und Gesundheitswesen (RTLS)** | Standorte von Personal, Patienten und Geräten, Raumbelegung, Alarme für Kühlkette und Umgebung |
| **Handel, Einkaufszentren und Supermärkte** | Ladenpläne, Regale und Einbauten, Besucher-Heatmaps, Diebstahlalarme, Wegfindung im Laden |
| **Fertigung und Fabriken (IoT)** | Maschinen und Sensoren im Grundriss, Live-Status, Wartungs- und Sicherheitsalarme |
| **Büros, Campus, Veranstaltungsorte und Museen** | Räume, Arbeitsplätze und Anlagen, Besucherführung, Veranstaltungslayouts |

---

## Preise

| | Kostenlose Testversion | Pro | Business und Services |
|---|---|---|---|
| **Preis** | $0 für 7 Tage, keine Kreditkarte | **60 $ / Monat** oder **600 $ / Jahr** | Angebot pro Projekt |
| **Hosting** | Unsere Cloud | Unsere Cloud | Unsere Cloud oder Ihre eigenen Server |
| **Standorte** | Bis zu 5 | Bis zu 4 | Pro Projekt vereinbart |
| **Editor, PDF-/DWG-Import, AI Map** | Enthalten | Enthalten | Enthalten |

Ein Standort ist ein Gebäude oder Gelände; Etagen, Formen, Tabellen und Berichte zählen nicht mit.
Das Zurückschreiben von Daten in Ihr WMS oder ERP, zusätzliche RTLS-Anbieter, schlüsselfertige Kartierung und
individuelle Apps werden pro Projekt angeboten. Alle Details: **[spatialmap.io/pricing](https://spatialmap.io/pricing)**.

---

## Dokumentation

Das Benutzerhandbuch finden Sie unter **[spatialmap.io/docs](https://spatialmap.io/docs)**:

- [Erste Schritte](https://spatialmap.io/docs/getting-started) ·
  [Standorte](https://spatialmap.io/docs/facilities)
- [Editor-Übersicht](https://spatialmap.io/docs/editor-overview) ·
  [Tastenkürzel](https://spatialmap.io/docs/keyboard-shortcuts) ·
  [Grundrisse](https://spatialmap.io/docs/tool-floor-plan)
- [Viewer](https://spatialmap.io/docs/viewer-overview) ·
  [Freigabelinks](https://spatialmap.io/docs/share-links-overview)
- [Datenverknüpfungen](https://spatialmap.io/docs/data-link-overview) ·
  [Integrationen](https://spatialmap.io/docs/integrations) ·
  [Tabellen und REST-API](https://spatialmap.io/docs/tables)
- [Tarife, Preise und Abrechnung](https://spatialmap.io/docs/plan-and-billing)

---

## Kontakt

Fragen, Demos, größere Projekte und Sicherheitsmeldungen:
**[contact@spatialmap.io](mailto:contact@spatialmap.io)** oder
[spatialmap.io/contact](https://spatialmap.io/contact).

## Copyright

© Spatial Map. Alle Rechte vorbehalten. Die Screenshots, Videos und Texte in diesem
Repository dürfen ohne Genehmigung nicht weiterverwendet werden. Kartenmaterial © Mapbox und
© OpenStreetMap-Mitwirkende.
