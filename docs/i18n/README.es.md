<div align="center">

<img src="../media/logo.png" alt="" height="64" />

# Spatial Map: software de mapas de interiores y gemelos digitales

[English](../../README.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [中文](README.zh-CN.md) · [العربية](README.ar.md)

**Convierte planos CAD, DWG y PDF en mapas de interiores 3D en vivo y gemelos digitales.**
Mapea almacenes, hospitales, centros comerciales, fábricas y campus planta por
planta y conecta datos en vivo de RTLS, RFID, BLE y sensores IoT, tu WMS o ERP,
o cualquier tabla, webhook o API. Míralo todo en el mapa con mapas de calor,
alertas, navegación paso a paso, paneles e informes.

[**Empieza una prueba gratuita**](https://spatialmap.io) ·
[**Demos en vivo**](https://spatialmap.io/showcase) ·
[**Precios**](https://spatialmap.io/pricing) ·
[**Documentación**](https://spatialmap.io/docs) ·
[Contacto](https://spatialmap.io/contact)

<a href="../media/spatial-map-overview.mp4"><img src="../media/showcase/platform.jpg" alt="Spatial Map: un mapa 3D en vivo para cada edificio, con las plantas apiladas y datos en vivo" width="100%" /></a>

▶ [**Ver el resumen de 90 segundos**](../media/spatial-map-overview.mp4)

</div>

---

> **Spatial Map es un producto comercial: en la nube en [spatialmap.io](https://spatialmap.io), o instalado en sus propios servidores como proyecto de Business & services.**
> El código fuente no está publicado. Las versiones de código abierto anteriores
> ya no se ofrecen, ni se mantienen ni tienen soporte. Este repositorio contiene
> la presentación del producto, capturas de pantalla y vídeos.

---

## Galería

Una sola aplicación para cada tipo de edificio. Cada imagen es una instalación creada en Spatial Map: plantas dibujadas sobre el plano real, con datos en vivo encima. Abre las [demos en vivo](https://spatialmap.io/showcase) para explorarlas en tu navegador.

| | |
|---|---|
| <img src="../media/showcase/warehouse.jpg" alt="Almacén: estanterías, inventario, personas y seguridad en un mismo mapa en vivo" /> **Almacenes**: estanterías, inventario, personas y seguridad | <img src="../media/showcase/hospital.jpg" alt="Hospital: camas, equipos, personas y seguridad en un mismo mapa en vivo" /> **Hospitales**: camas, equipos, personal y seguridad |
| <img src="../media/showcase/inventory.jpg" alt="Inventario: cada palé, en vivo" /> **Inventario**: cada estantería, caja, muelle y carretilla | <img src="../media/showcase/asset-management.jpg" alt="Gestión de activos: sabe dónde está cada activo" /> **Gestión de activos**: etiquetas, lectores y activos en varias plantas |
| <img src="../media/showcase/cold-chain.jpg" alt="Cadena de frío: mantén cada lote dentro del rango" /> **Cadena de frío**: zonas, puertas y alertas de temperatura | <img src="../media/showcase/logistics.jpg" alt="Logística: mueve la mercancía a tiempo" /> **Logística**: accesos, patio, muelles y palés |
| <img src="../media/showcase/supply-chain.jpg" alt="Cadena de suministro: mantén abastecida cada línea" /> **Fabricación y cadena de suministro**: muelles, almacenes, líneas y WIP | <img src="../media/showcase/anti-theft.jpg" alt="Antirrobo: frena las pérdidas en la puerta" /> **Antirrobo**: etiquetas RFID, arcos, cámaras y alarmas |
| <img src="../media/showcase/venue.jpg" alt="Recintos: mantén fluida cada multitud" /> **Recintos y estadios**: salas, accesos, colas y material | <img src="../media/showcase/museum.jpg" alt="Museos: visitantes, colecciones, seguridad y protección" /> **Museos**: visitantes, colecciones y seguridad |
| <img src="../media/showcase/retail.jpg" alt="Comercio: clientes, estanterías, personal y seguridad" /> **Comercio y supermercados**: clientes, estanterías y personal | <img src="../media/showcase/navigation.jpg" alt="Navegación de interiores paso a paso" /> **Navegación de interiores**: paso a paso, entre plantas |

---

## Funciones

### Del plano al mapa de interiores en vivo

| | |
|---|---|
| <img src="../media/showcase/museum.jpg" alt="Edificio de varias plantas dibujado sobre sus planos" width="420" /> | **Importa cualquier plano**: PDF, DWG (AutoCAD) o imagen, colocado sobre un mapa real y escalado con una herramienta de **calibración** (mide una longitud conocida). **AI Map** esboza muros, salas y puertas a partir del plano para que las revises. Dibuja muros que **se unen limpiamente en las esquinas**, áreas, puertas, escaleras, ascensores y escaleras mecánicas, **estanterías con ubicaciones** (rectas o **curvadas a lo largo de un trazado**), marcadores, etiquetas y modelos 3D. Una herramienta **Medir**, las **longitudes escritas** (`3.5`, `350cm`, `12'6`) y el bloqueo de ángulo dan precisión de CAD. |
| <img src="../media/multi-floor.webp" alt="Cada planta modelada a escala" width="420" /> | **Edificios de varias plantas en 3D**: cada planta apilada a su altura real, con vistas de referencia por planta, edición masiva, deshacer/rehacer, atajos de teclado y **exportación** a GeoJSON, CSV, XLSX y **3D `.glb`**. |
| <img src="../media/building-3d.webp" alt="Cualquier edificio en 3D con marcadores en vivo" width="420" /> | **Visor 3D en vivo y gemelo digital**: cada planta, estantería, ubicación, área y modelo 3D sobre un mapa real, con datos en vivo coloreados y etiquetados según tus propias reglas. El **modo enfoque** atenúa solo lo que tapa el elemento sobre el que haces clic. Comparte enlaces de solo lectura con las plantas, capas y filtros que elijas. |

### Datos en vivo: RTLS, RFID, BLE, IoT, WMS y ERP

<img src="../media/showcase/integrations.jpg" alt="Tus RFID, sensores y ERP en un mapa en vivo" width="100%" />

| | |
|---|---|
| <img src="../media/playback.webp" alt="Reproduce cualquier momento, lector por lector" width="420" /> | **Vínculos de datos**: vincula filas de tablas, APIs REST, webhooks, archivos o streams WebSocket en vivo a formas por nombre, código o coordenadas. Posiciones RTLS, lecturas RFID, etiquetas BLE, valores de sensores y registros de WMS / ERP llegan de la misma manera. La **reproducción del historial** repite cualquier momento. |
| <img src="../media/alerts.webp" alt="Cada alerta, ubicada en su lugar" width="420" /> | **Alertas**: reglas sobre cualquier tabla (una condición mantenida durante un tiempo, un valor sin actualizar o un recuento), comprobadas en el servidor, ubicadas en el mapa, con campana y sonido. |
| <img src="../media/reports.webp" alt="Informes integrados" width="420" /> | **Informes y paneles**: un generador de informes con KPIs, gráficos, tablas y filtros para quien los consulta, un **informe maestro** por instalación, informes listos para usar, diseños a pantalla completa del mapa, **mapas de calor** que se detienen en los muros, **agrupación de puntos** y **enlaces públicos a un solo informe**. |

### Navegación

| | |
|---|---|
| <img src="../media/navigation.webp" alt="Navegación de interiores paso a paso" width="420" /> | **Navegación de interiores paso a paso**: las rutas siguen los pasillos del edificio, atraviesan puertas y **cambian de planta** por escaleras y ascensores, con indicaciones paso a paso. |

### Además

- **Espacios de trabajo, miembros y roles personalizados**: roles integrados más
  tus propios conjuntos de permisos; los lectores solo pueden leer en la API, no
  solo en la interfaz.
- **Tablas** con importación CSV/XLSX, una API REST y tokens de acceso por tabla,
  fuentes de sondeo e historial de filas.
- **Soluciones** que agrupan instalaciones, informes y datos (por ejemplo, "Antirrobo").
- **Seis idiomas** (inglés, español, francés, alemán, chino y árabe con RTL),
  temas claro/oscuro y 46 paletas de colores.

---

## Casos de uso

| | |
|---|---|
| **Almacenes y logística (WMS)** | Estanterías y ubicaciones coloreadas según el stock, rutas de picking, muelles, carretillas y preparadores en el mapa, paneles de entradas y salidas |
| **Hospitales y salud (RTLS)** | Ubicación de personal, pacientes y equipos, ocupación de salas, alertas de cadena de frío y de entorno |
| **Comercio, centros comerciales y supermercados** | Planos de tienda, estanterías y mobiliario, mapas de calor de afluencia, alertas antirrobo, orientación en tienda |
| **Fabricación y fábricas (IoT)** | Máquinas y sensores en el plano, estado en vivo, alertas de mantenimiento y seguridad |
| **Oficinas, campus, recintos y museos** | Salas, puestos y activos, orientación de visitantes, distribuciones para eventos |

---

## Precios

| | Prueba gratuita | Pro | Business y servicios |
|---|---|---|---|
| **Precio** | $0 durante 7 días, sin tarjeta de crédito | **60 $ / mes** o **600 $ / año** | Presupuesto por proyecto |
| **Alojamiento** | Nuestra nube | Nuestra nube | Nuestra nube o sus propios servidores |
| **Instalaciones** | Hasta 5 | Hasta 4 | Acordadas por proyecto |
| **Editor, importación PDF / DWG, AI Map** | Incluido | Incluido | Incluido |

Una instalación es un edificio o un sitio; las plantas, formas, tablas e informes no cuentan.
La escritura de datos de vuelta a tu WMS o ERP, proveedores RTLS adicionales, el mapeo llave en mano y
las aplicaciones a medida se presupuestan por proyecto. Todos los detalles: **[spatialmap.io/pricing](https://spatialmap.io/pricing)**.

---

## Documentación

La guía de usuario está en **[spatialmap.io/docs](https://spatialmap.io/docs)**:

- [Primeros pasos](https://spatialmap.io/docs/getting-started) ·
  [Instalaciones](https://spatialmap.io/docs/facilities)
- [Resumen del editor](https://spatialmap.io/docs/editor-overview) ·
  [Atajos de teclado](https://spatialmap.io/docs/keyboard-shortcuts) ·
  [Planos](https://spatialmap.io/docs/tool-floor-plan)
- [Visor](https://spatialmap.io/docs/viewer-overview) ·
  [Enlaces para compartir](https://spatialmap.io/docs/share-links-overview)
- [Vínculos de datos](https://spatialmap.io/docs/data-link-overview) ·
  [Integraciones](https://spatialmap.io/docs/integrations) ·
  [Tablas y API REST](https://spatialmap.io/docs/tables)
- [Planes, precios y facturación](https://spatialmap.io/docs/plan-and-billing)

---

## Contacto

Preguntas, demos, proyectos más grandes e informes de seguridad:
**[contact@spatialmap.io](mailto:contact@spatialmap.io)** o
[spatialmap.io/contact](https://spatialmap.io/contact).

## Copyright

© Spatial Map. Todos los derechos reservados. Las capturas de pantalla, los vídeos y el texto de este
repositorio no pueden reutilizarse sin permiso. Imágenes de mapa © Mapbox y
© colaboradores de OpenStreetMap.
