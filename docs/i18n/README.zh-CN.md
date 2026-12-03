<div align="center">

<img src="../media/logo.png" alt="" height="64" />

# Spatial Map：室内地图与数字孪生软件

[English](../../README.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **中文** · [العربية](README.ar.md)

**把 CAD、DWG 和 PDF 平面图变成实时 3D 室内地图和数字孪生。**
逐层绘制仓库、医院、商场、工厂和园区，再接入来自 RTLS、RFID、BLE 和 IoT 传感器、
WMS 或 ERP，以及任意数据表、Webhook 或 API 的实时数据。在地图上通过热力图、
告警、逐步室内导航、仪表盘和报表查看一切。

[**开始免费试用**](https://spatialmap.io) ·
[**在线演示**](https://spatialmap.io/showcase) ·
[**价格**](https://spatialmap.io/pricing) ·
[**文档**](https://spatialmap.io/docs) ·
[联系我们](https://spatialmap.io/contact)

<a href="../media/spatial-map-overview.mp4"><img src="../media/showcase/platform.jpg" alt="Spatial Map：每栋建筑一张实时 3D 地图，楼层叠放并带有实时数据" width="100%" /></a>

▶ [**观看 90 秒概览**](../media/spatial-map-overview.mp4)

</div>

---

> **Spatial Map 是商业产品：可使用 [spatialmap.io](https://spatialmap.io) 的云端服务，也可作为 Business & services 项目安装在您自己的服务器上。**
> 源代码不公开。此前的开源版本不再提供、维护或支持。本仓库仅保存产品介绍、
> 截图和视频。

---

## 案例展示

一个应用覆盖各类建筑。每张图都是在 Spatial Map 中搭建的设施：楼层画在真实平面图上，实时数据叠加其上。打开[在线演示](https://spatialmap.io/showcase)，即可在浏览器中体验。

| | |
|---|---|
| <img src="../media/showcase/warehouse.jpg" alt="仓库：货架、库存、人员与安全汇聚在一张实时地图上" /> **仓库**：货架、库存、人员与安全 | <img src="../media/showcase/hospital.jpg" alt="医院：床位、设备、人员与安全汇聚在一张实时地图上" /> **医院**：床位、设备、人员与安全 |
| <img src="../media/showcase/inventory.jpg" alt="库存：每个托盘，实时可见" /> **库存**：每个货架、纸箱、装卸口和叉车 | <img src="../media/showcase/asset-management.jpg" alt="资产管理：掌握每件资产的位置" /> **资产管理**：跨楼层的标签、读写器和资产 |
| <img src="../media/showcase/cold-chain.jpg" alt="冷链：让每个批次保持在温度区间内" /> **冷链**：区域、门和温度告警 | <img src="../media/showcase/logistics.jpg" alt="物流：让货物准时流转" /> **物流**：门岗、堆场、装卸口和托盘 |
| <img src="../media/showcase/supply-chain.jpg" alt="供应链：保证每条产线供料" /> **制造与供应链**：装卸口、库房、产线和在制品 | <img src="../media/showcase/anti-theft.jpg" alt="防盗：在门口阻止损耗" /> **防盗**：RFID 标签、门禁、摄像头和警报 |
| <img src="../media/showcase/venue.jpg" alt="场馆：让每一波人流保持顺畅" /> **场馆与体育场**：展厅、入口、排队和设备 | <img src="../media/showcase/museum.jpg" alt="博物馆：访客、藏品、安保与安全" /> **博物馆**：访客、藏品与安保 |
| <img src="../media/showcase/retail.jpg" alt="零售：顾客、货架、员工与安全" /> **零售与超市**：顾客、货架和员工 | <img src="../media/showcase/navigation.jpg" alt="逐步室内导航" /> **室内导航**：逐步导航，跨越楼层 |

---

## 功能

### 从平面图到实时室内地图

| | |
|---|---|
| <img src="../media/showcase/museum.jpg" alt="在平面图上绘制的多层建筑" width="420" /> | **导入任意平面图**：PDF、DWG（AutoCAD）或图片，放置在真实地图上，并用**校准**工具按已知长度缩放。**AI Map** 会根据平面图起草墙体、房间和门，供你审阅。绘制在拐角处**自动对接**的墙体、区域、门、楼梯、电梯和扶梯、**带货位的货架**（直线或**沿路径弯曲**）、标记、文字和 3D 模型。**测量**工具、**输入长度**（`3.5`、`350cm`、`12'6`）和角度锁定带来 CAD 级精度。 |
| <img src="../media/multi-floor.webp" alt="每一层都按比例建模" width="420" /> | **3D 多层建筑**：每层按真实高度叠放，支持分层参考视图、批量编辑、撤销/重做、快捷键，以及**导出**为 GeoJSON、CSV、XLSX 和 **3D `.glb`**。 |
| <img src="../media/building-3d.webp" alt="任意建筑的 3D 实时视图" width="420" /> | **实时 3D 查看器与数字孪生**：每层、货架、货位、区域和 3D 模型都显示在真实地图上，实时数据按你自己的规则着色和标注。**聚焦模式**只淡化挡住你所点击对象的部分。可分享只读链接，并指定要显示的楼层、图层和筛选条件。 |

### 实时数据：RTLS、RFID、BLE、IoT、WMS 和 ERP

<img src="../media/showcase/integrations.jpg" alt="RFID、传感器和 ERP 数据汇聚在一张实时地图上" width="100%" />

| | |
|---|---|
| <img src="../media/playback.webp" alt="回放任意时刻，逐个读写器查看" width="420" /> | **数据链接**：按名称、编码或坐标，把数据表、REST API、Webhook、文件或实时 WebSocket 数据流中的记录绑定到形状上。RTLS 位置、RFID 读数、BLE 标签、传感器数值以及 WMS / ERP 记录都以同样的方式接入。**历史回放**可重现任意时刻。 |
| <img src="../media/alerts.webp" alt="每条告警都定位到现场" width="420" /> | **告警**：针对任意数据表的规则（持续一段时间的条件、数据过期或计数），在服务器端检查，在地图上定位，并有铃铛和提示音。 |
| <img src="../media/reports.webp" alt="内置报表" width="420" /> | **报表与仪表盘**：报表生成器，含 KPI、图表、表格和查看者筛选器，每个设施一份**主报表**，现成报表，全屏地图布局，在墙体处截止的**热力图**、**点聚合**，以及**单个报表的公开链接**。 |

### 室内导航

| | |
|---|---|
| <img src="../media/navigation.webp" alt="逐步室内导航" width="420" /> | **逐步室内导航**：路线沿建筑内的走廊、穿过门，并通过楼梯和电梯**跨楼层**，提供逐步指引。 |

### 更多

- **工作区、成员和自定义角色**：内置角色加上你自己的
  权限集；查看者在 API 层面同样只读，而不仅仅是界面上。
- **数据表**：CSV/XLSX 导入，REST API，每张表独立的 Bearer 令牌，
  轮询数据源和行历史。
- **解决方案**：把设施、报表和数据分组（例如“防盗”）。
- **六种语言**（英语、西班牙语、法语、德语、中文、阿拉伯语含 RTL），
  浅色/深色主题和 46 套配色。

---

## 应用场景

| | |
|---|---|
| **仓储与物流（WMS）** | 按库存着色的货架和货位、拣货路径、装卸口、叉车和拣货员位置，入库 / 出库仪表盘 |
| **医院与医疗（RTLS）** | 人员、患者和设备定位，房间占用，冷链和环境告警 |
| **零售、商场与超市** | 门店布局、货架和陈列设备、客流热力图、防盗告警、店内导航 |
| **制造与工厂（IoT）** | 平面图上的设备与传感器、实时状态、维护与安全告警 |
| **办公、园区、场馆与博物馆** | 房间、工位和资产，访客导航，活动布局 |

---

## 价格

| | 免费试用 | Pro | 企业版与服务 |
|---|---|---|---|
| **价格** | 7 天 免费，$0，无需信用卡 | **$60 / 月** 或 **$600 / 年** | 按项目报价 |
| **部署** | 我们的云 | 我们的云 | 我们的云或您自己的服务器 |
| **设施数量** | 最多 5 个 | 最多 4 个 | 按项目约定 |
| **编辑器、PDF / DWG 导入、AI Map** | 包含 | 包含 | 包含 |

一个设施指一栋建筑或一处场地；楼层、形状、数据表和报表不计入数量。
向你的 WMS 或 ERP 回写数据、额外的 RTLS 厂商对接、代为建图以及
定制应用均按项目报价。完整详情：**[spatialmap.io/pricing](https://spatialmap.io/pricing)**。

---

## 文档

用户指南位于 **[spatialmap.io/docs](https://spatialmap.io/docs)**：

- [快速入门](https://spatialmap.io/docs/getting-started) ·
  [设施](https://spatialmap.io/docs/facilities)
- [编辑器概览](https://spatialmap.io/docs/editor-overview) ·
  [键盘快捷键](https://spatialmap.io/docs/keyboard-shortcuts) ·
  [平面图](https://spatialmap.io/docs/tool-floor-plan)
- [查看器](https://spatialmap.io/docs/viewer-overview) ·
  [分享链接](https://spatialmap.io/docs/share-links-overview)
- [数据链接](https://spatialmap.io/docs/data-link-overview) ·
  [集成](https://spatialmap.io/docs/integrations) ·
  [数据表与 REST API](https://spatialmap.io/docs/tables)
- [套餐、价格与账单](https://spatialmap.io/docs/plan-and-billing)

---

## 联系我们

问题咨询、演示、大型项目和安全问题报告：
**[contact@spatialmap.io](mailto:contact@spatialmap.io)** 或
[spatialmap.io/contact](https://spatialmap.io/contact)。

## 版权

© Spatial Map。保留所有权利。本仓库中的截图、视频和文字未经许可不得复用。
地图影像 © Mapbox 和 © OpenStreetMap 贡献者。
