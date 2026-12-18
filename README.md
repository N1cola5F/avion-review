# Quel avion pour quelle mission ? · 飞机与航空运输系统中法双语复习空间 (ZFAI P2023)

- **Live Site (GitHub Pages)**: https://n1cola5f.github.io/avion-review/
- **Companion Courses**: [Meteorology · 气象学](https://n1cola5f.github.io/meteorology-review/) · [Digital Electronics · 数字电子学](https://n1cola5f.github.io/digital-electronics-review/) · [AeroNav · 航空导航](https://n1cola5f.github.io/aeronav-review/)

## Highlights
- **3D 驾驶舱全景飞行 + 9 类 3D 飞机编队（Delos 整数晶格 + WebGL 实时渲染 / CPU 回退）**：
  - 支持双航线一键切换：**河谷、山城与海湾**，以及基于真实三维建筑数据的**纽约 · 曼哈顿中城**（含 2,215 栋真实建筑体块、18 座高精度 LoD2 地标立面与尖顶、中央公园绿地及哈德逊河天际线回望航线），支持拖拽环视与无 WebGL 环境的软件渲染回退。
  - 驾驶舱视图内嵌实时 PFD 姿态球、NAV 移动航图（含周边交通标示）、ENG 转速双表及风挡航向刻度；空中编队涵盖 9 类机型（双发双垂尾 / 鸭翼三角翼 / 单发轻型三款战斗机 + 双发涡扇、四发宽体、支线涡桨、后置公务机、三角翼超声速、轻型通航），客机压坡度受限、战斗机支持倒飞与翻滚机动，并配有翼尖/发动机尾迹与尾焰；支持 5 种渲染风格（Delos 点阵 / 微点云 / ASCII / 几何微符 / 彩色 3D）。
  - 首页主视觉为 Z-Buffer + 4×4 Bayer 抖动的 Delos 风格可旋转 3D 飞机点阵模型，支持拖拽旋转（松手停留 2 秒后平滑回正）及点击触发粒子旋涡重组切换全部 9 类机型。
- **双主题无缝切换（深色 Delos 夜间 / 浅色《数字电子学》学术纸面）**：右下角太阳/月亮按钮一键切换深色夜间模式与暖色古典学术纸面（`#f8f4e9` 纸面 + `#202839` 顶栏 + 墨色 3D 飞机点阵与自适应矢量图表）。
- **严格回归课件官方法语措辞（中文 / Français / 中法对照）**：三讲 42 组主题卡与自测问答全部回归 ZFAI P2023 课件官方法语，配 37 条官方法语核心术语速记，中文使用思源宋体裁剪子集，法文与数字使用 Times New Roman，数学公式使用离线 KaTeX。
- **102 页原始法语 PDF 全覆盖 + TD 1–4 全 54 子问独立核验 + 7 组实时交互实验**：覆盖全部 7 份原件，内置原页弹窗缩放、讲义疑似笔误核对、隐藏中文线索纯法语刷题与错题本。

## Data Attribution (NYC Midtown Manhattan 3D Model)
- Building geometry derived from [GeoRocket Enhanced New York City 3D Building Model (release 20v5, tile DA12)](https://github.com/georocket/new-york-city-model-enhanced), based on the [NYC 3D Building Model](https://www1.nyc.gov/site/doitt/initiatives/3d-building.page) and [PLUTO](https://www1.nyc.gov/site/planning/data-maps/open-data/dwn-pluto-mappluto.page) ([NYC.gov Terms of Use](https://www.nyc.gov/home/terms-of-use.page)).
- Simplified NYC shoreline derived from NYC Department of City Planning [Borough Boundaries](https://www.nyc.gov/content/planning/pages/resources/datasets/borough-boundaries). Full verbatim permission notices are embedded inside `index.html`.
