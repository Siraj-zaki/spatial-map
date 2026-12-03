<div align="center">

<img src="../media/logo.png" alt="" height="64" />

# Spatial Map : logiciel de cartographie intérieure et de jumeaux numériques

[English](../../README.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [中文](README.zh-CN.md) · [العربية](README.ar.md)

**Transformez vos plans CAO, DWG et PDF en cartes intérieures 3D en direct et en jumeaux numériques.**
Cartographiez entrepôts, hôpitaux, centres commerciaux, usines et campus étage
par étage, puis connectez les données en direct de vos systèmes RTLS, RFID, BLE
et capteurs IoT, de votre WMS ou ERP, ou de n’importe quelle table, webhook ou
API. Suivez le tout sur la carte avec cartes de chaleur, alertes, navigation pas
à pas, tableaux de bord et rapports.

[**Démarrer un essai gratuit**](https://spatialmap.io) ·
[**Démos en direct**](https://spatialmap.io/showcase) ·
[**Tarifs**](https://spatialmap.io/pricing) ·
[**Documentation**](https://spatialmap.io/docs) ·
[Contact](https://spatialmap.io/contact)

<a href="../media/spatial-map-overview.mp4"><img src="../media/showcase/platform.jpg" alt="Spatial Map : une carte 3D en direct pour chaque bâtiment, étages empilés avec données en direct" width="100%" /></a>

▶ [**Voir la présentation de 90 secondes**](../media/spatial-map-overview.mp4)

</div>

---

> **Spatial Map est un produit commercial : hébergé dans le cloud sur [spatialmap.io](https://spatialmap.io), ou installé sur vos propres serveurs dans le cadre d’un projet Business & services.**
> Le code source n’est pas publié. Les anciennes versions open source ne sont
> plus proposées, maintenues ni prises en charge. Ce dépôt contient la présentation
> du produit, des captures d’écran et des vidéos.

---

## Vitrine

Une seule application pour tous les types de bâtiments. Chaque image est un site créé dans Spatial Map : étages dessinés sur le vrai plan, avec les données en direct par-dessus. Ouvrez les [démos en direct](https://spatialmap.io/showcase) pour les explorer dans votre navigateur.

| | |
|---|---|
| <img src="../media/showcase/warehouse.jpg" alt="Entrepôt : rayonnages, stock, personnes et sécurité sur une seule carte en direct" /> **Entrepôts** : rayonnages, stock, personnes et sécurité | <img src="../media/showcase/hospital.jpg" alt="Hôpital : lits, équipements, personnes et sécurité sur une seule carte en direct" /> **Hôpitaux** : lits, équipements, personnel et sécurité |
| <img src="../media/showcase/inventory.jpg" alt="Stocks : chaque palette, en direct" /> **Stocks** : chaque rayonnage, carton, quai et chariot | <img src="../media/showcase/asset-management.jpg" alt="Gestion des actifs : sachez où se trouve chaque actif" /> **Gestion des actifs** : étiquettes, lecteurs et actifs sur plusieurs étages |
| <img src="../media/showcase/cold-chain.jpg" alt="Chaîne du froid : gardez chaque lot dans la plage" /> **Chaîne du froid** : zones, portes et alertes de température | <img src="../media/showcase/logistics.jpg" alt="Logistique : acheminez le fret à l’heure" /> **Logistique** : accès, cour, quais et palettes |
| <img src="../media/showcase/supply-chain.jpg" alt="Chaîne d’approvisionnement : gardez chaque ligne approvisionnée" /> **Production et chaîne d’approvisionnement** : quais, magasins, lignes et en-cours | <img src="../media/showcase/anti-theft.jpg" alt="Antivol : stoppez la démarque à la porte" /> **Antivol** : étiquettes RFID, portiques, caméras et alarmes |
| <img src="../media/showcase/venue.jpg" alt="Salles : gardez chaque foule fluide" /> **Salles et stades** : halls, accès, files et matériel | <img src="../media/showcase/museum.jpg" alt="Musées : visiteurs, collections, sûreté et sécurité" /> **Musées** : visiteurs, collections et sûreté |
| <img src="../media/showcase/retail.jpg" alt="Commerce : clients, rayons, personnel et sécurité" /> **Commerce et supermarchés** : clients, rayons et personnel | <img src="../media/showcase/navigation.jpg" alt="Navigation intérieure pas à pas" /> **Navigation intérieure** : pas à pas, entre les étages |

---

## Fonctionnalités

### Du plan à la carte intérieure en direct

| | |
|---|---|
| <img src="../media/showcase/museum.jpg" alt="Bâtiment multi-étages dessiné sur ses plans" width="420" /> | **Importez n’importe quel plan** : PDF, DWG (AutoCAD) ou image, placé sur une vraie carte et mis à l’échelle avec un outil de **calibrage** (mesure d’une longueur connue). **AI Map** esquisse murs, pièces et portes à partir du plan, pour que vous les vérifiiez. Dessinez des murs qui **se raccordent proprement aux angles**, des zones, portes, escaliers, ascenseurs et escalators, des **rayonnages avec emplacements** (droits ou **courbés le long d’un tracé**), des repères, étiquettes et modèles 3D. Un outil **Mesurer**, des **longueurs saisies** (`3.5`, `350cm`, `12'6`) et un verrouillage d’angle offrent la précision d’un logiciel de CAO. |
| <img src="../media/multi-floor.webp" alt="Chaque étage modélisé à l’échelle" width="420" /> | **Bâtiments multi-étages en 3D** : chaque étage empilé à sa hauteur réelle, avec vues de référence par étage, modification en masse, annuler/rétablir, raccourcis clavier et **export** GeoJSON, CSV, XLSX et **3D `.glb`**. |
| <img src="../media/building-3d.webp" alt="N’importe quel bâtiment en 3D avec repères en direct" width="420" /> | **Visionneuse 3D en direct et jumeau numérique** : chaque étage, rayonnage, emplacement, zone et modèle 3D sur une vraie carte, avec des données en direct colorées et étiquetées selon vos propres règles. Le **mode focus** n’estompe que ce qui gêne la vue de l’élément sur lequel vous cliquez. Partagez des liens en lecture seule avec les étages, couches et filtres de votre choix. |

### Données en direct : RTLS, RFID, BLE, IoT, WMS et ERP

<img src="../media/showcase/integrations.jpg" alt="Vos RFID, capteurs et ERP sur une carte en direct" width="100%" />

| | |
|---|---|
| <img src="../media/playback.webp" alt="Rejouez n’importe quel moment, lecteur par lecteur" width="420" /> | **Liens de données** : reliez les lignes de tables, d’API REST, de webhooks, de fichiers ou de flux WebSocket en direct aux formes par nom, code ou coordonnées. Positions RTLS, lectures RFID, balises BLE, valeurs de capteurs et enregistrements WMS / ERP arrivent de la même façon. La **relecture de l’historique** rejoue n’importe quel moment. |
| <img src="../media/alerts.webp" alt="Chaque alerte localisée sur place" width="420" /> | **Alertes** : règles sur n’importe quelle table (une condition maintenue pendant une durée, une valeur périmée ou un comptage), vérifiées côté serveur, localisées sur la carte, avec cloche et signal sonore. |
| <img src="../media/reports.webp" alt="Rapports intégrés" width="420" /> | **Rapports et tableaux de bord** : un générateur de rapports avec KPI, graphiques, tableaux et filtres pour les lecteurs, un **rapport maître** par site, des rapports prêts à l’emploi, des mises en page plein écran de la carte, des **cartes de chaleur** qui s’arrêtent aux murs, le **regroupement de points** et des **liens publics vers un seul rapport**. |

### Navigation

| | |
|---|---|
| <img src="../media/navigation.webp" alt="Navigation intérieure pas à pas" width="420" /> | **Navigation intérieure pas à pas** : les itinéraires suivent les couloirs du bâtiment, traversent les portes et **changent d’étage** par escaliers et ascenseurs, avec des instructions étape par étape. |

### Et aussi

- **Espaces de travail, membres et rôles personnalisés** : des rôles intégrés et
  vos propres jeux de permissions ; les lecteurs sont en lecture seule sur l’API,
  pas seulement dans l’interface.
- **Tables** avec import CSV/XLSX, une API REST et des jetons d’accès par table,
  des sources interrogées à intervalle régulier et l’historique des lignes.
- **Solutions** : regroupez sites, rapports et données (par exemple « Antivol »).
- **Six langues** (anglais, espagnol, français, allemand, chinois, arabe avec RTL),
  thèmes clair/sombre et 46 palettes de couleurs.

---

## Cas d’usage

| | |
|---|---|
| **Entrepôts et logistique (WMS)** | Rayonnages et emplacements colorés selon le stock, chemins de préparation, quais, chariots et préparateurs sur la carte, tableaux de bord d’entrées / sorties |
| **Hôpitaux et santé (RTLS)** | Localisation du personnel, des patients et des équipements, occupation des salles, alertes chaîne du froid et environnement |
| **Commerce, centres commerciaux et supermarchés** | Plans de magasin, rayons et mobilier, cartes de chaleur de fréquentation, alertes antivol, orientation en magasin |
| **Production et usines (IoT)** | Machines et capteurs sur le plan, état en direct, alertes maintenance et sécurité |
| **Bureaux, campus, salles d’événements et musées** | Salles, postes et actifs, orientation des visiteurs, plans d’événements |

---

## Tarifs

| | Essai gratuit | Pro | Business et services |
|---|---|---|---|
| **Prix** | $0 pendant 7 jours, sans carte bancaire | **60 $ / mois** ou **600 $ / an** | Devis par projet |
| **Hébergement** | Notre cloud | Notre cloud | Notre cloud ou vos propres serveurs |
| **Sites** | Jusqu’à 5 | Jusqu’à 4 | Définis par projet |
| **Éditeur, import PDF / DWG, AI Map** | Inclus | Inclus | Inclus |

Un site est un bâtiment ou un emplacement ; les étages, formes, tables et rapports ne comptent pas.
L’écriture de données vers votre WMS ou ERP, les fournisseurs RTLS supplémentaires, la cartographie clé en main et
les applications sur mesure font l’objet d’un devis par projet. Tous les détails : **[spatialmap.io/pricing](https://spatialmap.io/pricing)**.

---

## Documentation

Le guide utilisateur est sur **[spatialmap.io/docs](https://spatialmap.io/docs)** :

- [Premiers pas](https://spatialmap.io/docs/getting-started) ·
  [Sites](https://spatialmap.io/docs/facilities)
- [Présentation de l’éditeur](https://spatialmap.io/docs/editor-overview) ·
  [Raccourcis clavier](https://spatialmap.io/docs/keyboard-shortcuts) ·
  [Plans](https://spatialmap.io/docs/tool-floor-plan)
- [Visionneuse](https://spatialmap.io/docs/viewer-overview) ·
  [Liens de partage](https://spatialmap.io/docs/share-links-overview)
- [Liens de données](https://spatialmap.io/docs/data-link-overview) ·
  [Intégrations](https://spatialmap.io/docs/integrations) ·
  [Tables et API REST](https://spatialmap.io/docs/tables)
- [Offres, tarifs et facturation](https://spatialmap.io/docs/plan-and-billing)

---

## Contact

Questions, démos, projets plus importants et signalements de sécurité :
**[contact@spatialmap.io](mailto:contact@spatialmap.io)** ou
[spatialmap.io/contact](https://spatialmap.io/contact).

## Copyright

© Spatial Map. Tous droits réservés. Les captures d’écran, vidéos et textes de ce
dépôt ne peuvent pas être réutilisés sans autorisation. Imagerie cartographique © Mapbox et
© contributeurs OpenStreetMap.
