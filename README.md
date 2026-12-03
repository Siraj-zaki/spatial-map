<div align="center">

<img src="docs/media/logo.png" alt="" height="64" />

# Spatial Map: indoor mapping and digital twin software

**English** · [Español](docs/i18n/README.es.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [中文](docs/i18n/README.zh-CN.md) · [العربية](docs/i18n/README.ar.md)

**Turn CAD, DWG and PDF floor plans into live 3D indoor maps and digital twins.**
Map warehouses, hospitals, malls, factories and campuses floor by floor, then
connect live data from RTLS, RFID, BLE and IoT sensors, your WMS or ERP, or any
table, webhook or API. Watch it all on the map with heatmaps, alerts,
turn-by-turn wayfinding, dashboards and reports.

[**Start a free trial**](https://spatialmap.io) ·
[**Live demos**](https://spatialmap.io/showcase) ·
[**Pricing**](https://spatialmap.io/pricing) ·
[**Documentation**](https://spatialmap.io/docs) ·
[Contact](https://spatialmap.io/contact)

<a href="docs/media/spatial-map-overview.mp4"><img src="docs/media/showcase/platform.jpg" alt="Spatial Map: one live 3D map for every building, floors stacked with live data" width="100%" /></a>

▶ [**Watch the 90-second overview**](docs/media/spatial-map-overview.mp4)

</div>

---

> **Spatial Map is a commercial product: hosted in the cloud at [spatialmap.io](https://spatialmap.io), or installed on your own servers as a Business & services project.**
> The source code is not published. Earlier open-source releases are no longer
> offered, maintained or supported. This repository holds the product overview,
> screenshots and videos.

---

## Showcase

One app for every kind of building. Each of these is a facility built in Spatial Map: floors drawn over the
real floor plan, with live data on top. Open the [live demos](https://spatialmap.io/showcase) to explore them in your browser.

| | |
|---|---|
| <img src="docs/media/showcase/warehouse.jpg" alt="Warehouse: racks, inventory, people and safety on one live map" /> **Warehouses**: racks, inventory, people and safety | <img src="docs/media/showcase/hospital.jpg" alt="Hospital: beds, devices, people and safety on one live map" /> **Hospitals**: beds, devices, staff and safety |
| <img src="docs/media/showcase/inventory.jpg" alt="Inventory: every pallet, live" /> **Inventory**: every rack, carton, dock and forklift | <img src="docs/media/showcase/asset-management.jpg" alt="Asset management: know where every asset is" /> **Asset management**: tags, readers and assets across floors |
| <img src="docs/media/showcase/cold-chain.jpg" alt="Cold chain: keep every batch in band" /> **Cold chain**: zones, doors and temperature alerts | <img src="docs/media/showcase/logistics.jpg" alt="Logistics: move freight on time" /> **Logistics**: gates, yard, docks and pallets |
| <img src="docs/media/showcase/supply-chain.jpg" alt="Supply chain: keep every line supplied" /> **Manufacturing and supply chain**: docks, stores, lines and WIP | <img src="docs/media/showcase/anti-theft.jpg" alt="Anti-theft: stop shrink at the door" /> **Anti-theft**: RFID tags, gates, cameras and alarms |
| <img src="docs/media/showcase/venue.jpg" alt="Venues: keep every crowd flowing" /> **Venues and stadiums**: halls, gates, queues and kit | <img src="docs/media/showcase/museum.jpg" alt="Museums: visitors, collections, security and safety" /> **Museums**: visitors, collections and security |
| <img src="docs/media/showcase/retail.jpg" alt="Retail: shoppers, shelves, staff and safety" /> **Retail and supermarkets**: shoppers, shelves and staff | <img src="docs/media/showcase/navigation.jpg" alt="Turn-by-turn indoor navigation" /> **Indoor navigation**: turn by turn, across floors |

---

## Features

### From floor plan to live indoor map

| | |
|---|---|
| <img src="docs/media/showcase/museum.jpg" alt="Multi-floor building drawn over its floor plans" width="420" /> | **Import any floor plan**: PDF, DWG (AutoCAD) or an image, placed on a real map and scaled with a **calibration** tool (measure a known length). **AI Map** drafts walls, rooms and doors from the plan for you to review. Draw walls that **join cleanly at corners**, areas, doors, stairs, lifts and escalators, **racks with bins** (straight or **bent along a path**), markers, labels and 3D models. A **Measure** tool, **typed lengths** (`3.5`, `350cm`, `12'6`) and an angle lock make it CAD-precise. |
| <img src="docs/media/multi-floor.webp" alt="Every floor modelled to scale" width="420" /> | **Multi-floor buildings in 3D**: every floor stacked at its real height, with per-floor reference views, bulk editing, undo/redo, keyboard shortcuts, and **export** to GeoJSON, CSV, XLSX and **3D `.glb`**. |
| <img src="docs/media/building-3d.webp" alt="Any building in 3D with live markers" width="420" /> | **Live 3D viewer and digital twin**: every floor, rack, bin, area and 3D model on a real map, with live data coloured and labelled by your own rules. **Focus mode** fades only what is in the way of the item you click. Share read-only links with chosen floors, layers and filters. |

### Live data: RTLS, RFID, BLE, IoT, WMS and ERP

<img src="docs/media/showcase/integrations.jpg" alt="Your RFID, sensors and ERP on one live map" width="100%" />

| | |
|---|---|
| <img src="docs/media/playback.webp" alt="Replay any moment, reader by reader" width="420" /> | **Data links**: bind rows from tables, REST APIs, webhooks, files or live WebSocket streams to shapes by name, code or coordinates. RTLS positions, RFID reads, BLE tags, sensor values and WMS / ERP records all arrive the same way. **History playback** replays any moment. |
| <img src="docs/media/alerts.webp" alt="Every alert pinned to the spot" width="420" /> | **Alerts**: rules over any table (a condition, held for a duration, a stale value, or a count), checked on the server, pinned to the spot on the map, with a bell and a chime. |
| <img src="docs/media/reports.webp" alt="Reports built in" width="420" /> | **Reports and dashboards**: a report builder with KPIs, charts, tables and viewer filters, a **master report** per facility, ready-made reports, full-map layouts, **heatmaps** that stop at walls, **point clustering**, and **public links to a single report**. |

### Wayfinding

| | |
|---|---|
| <img src="docs/media/navigation.webp" alt="Turn-by-turn indoor navigation" width="420" /> | **Turn-by-turn indoor navigation**: routes follow the building's corridors, pass through doors and go **across floors** by stairs and lifts, with step-by-step directions. |

### And also

- **Workspaces, members and custom roles**: built-in roles plus your own
  permission sets; viewers are read-only on the API, not just in the UI.
- **Tables** with CSV/XLSX import, a REST API and bearer tokens per table,
  polling sources and row history.
- **Solutions** group facilities, reports and data (for example "Anti-theft").
- **Six languages** (English, Spanish, French, German, Chinese, Arabic with RTL),
  light/dark themes and 46 colour palettes.

---

## Use cases

| | |
|---|---|
| **Warehouses and logistics (WMS)** | Racks and bins coloured by stock, pick paths, dock doors, forklifts and pickers on the map, inbound / outbound dashboards |
| **Hospitals and healthcare (RTLS)** | Staff, patient and equipment locations, room occupancy, cold-chain and environment alerts |
| **Retail, malls and supermarkets** | Store layouts, shelves and fixtures, footfall heatmaps, anti-theft alerts, in-store wayfinding |
| **Manufacturing and factories (IoT)** | Machines and sensors on the floor plan, live status, maintenance and safety alerts |
| **Offices, campuses, venues and museums** | Rooms, desks and assets, visitor wayfinding, event layouts |

---

## Pricing

| | Free trial | Pro | Business & services |
|---|---|---|---|
| **Price** | $0 for 7 days, no credit card | **$60 / month** or **$600 / year** | Quoted per project |
| **Hosting** | Our cloud | Our cloud | Our cloud or your own servers |
| **Facilities** | Up to 5 | Up to 4 | Agreed per project |
| **Editor, PDF / DWG import, AI Map** | Included | Included | Included |

A facility is one building or site; floors, shapes, tables and reports don't count.
On-premises installs, data write-back to your WMS or ERP, extra RTLS vendors, done-for-you mapping and
custom apps are quoted per project. Full details: **[spatialmap.io/pricing](https://spatialmap.io/pricing)**.

---

## Documentation

The user guide is at **[spatialmap.io/docs](https://spatialmap.io/docs)**:

- [Getting started](https://spatialmap.io/docs/getting-started) ·
  [Facilities](https://spatialmap.io/docs/facilities)
- [Editor overview](https://spatialmap.io/docs/editor-overview) ·
  [Keyboard shortcuts](https://spatialmap.io/docs/keyboard-shortcuts) ·
  [Floor plans](https://spatialmap.io/docs/tool-floor-plan)
- [Viewer](https://spatialmap.io/docs/viewer-overview) ·
  [Share links](https://spatialmap.io/docs/share-links-overview)
- [Data links](https://spatialmap.io/docs/data-link-overview) ·
  [Integrations](https://spatialmap.io/docs/integrations) ·
  [Tables & REST API](https://spatialmap.io/docs/tables)
- [Plans, pricing and billing](https://spatialmap.io/docs/plan-and-billing)

---

## Contact

Questions, demos, larger projects and security reports:
**[contact@spatialmap.io](mailto:contact@spatialmap.io)** or
[spatialmap.io/contact](https://spatialmap.io/contact).

## Copyright

© Spatial Map. All rights reserved. The screenshots, videos and text in this
repository may not be reused without permission. Map imagery © Mapbox and
© OpenStreetMap contributors.
