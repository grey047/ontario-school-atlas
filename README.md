# 安省学区选址地图

在一张街道地图上查看安省上榜学校的招生边界、课程项目，以及几所学校共同覆盖的地段。[打开地图](https://grey047.github.io/ontario-school-atlas/)

## 使用地图

搜索学校名称或编号，点击学校可查看 Fraser 排名、普通学区及已核实的 AP、IB、Gifted 项目。右栏列出与这所学校有交集的上榜小学和高中。

点击「多选学校」，从地图、搜索结果或榜单加入学校。金色密斜线是所有已选学校的共同区域，右栏显示面积。可以用 St. Robert、Thornlea 和 Bayview Fairways 试用三校组合，也可以搜索公开校址 `255 Bayview Fairways Drive` 查看它与组合的关系。

## 数据范围与来源

- **排名**取自 Fraser Institute 2025 版报告中的 2023–24 单年省排名。两个学段分别保留前 100 名及并列学校，共 109 条小学记录和 110 条高中记录。[小学报告](https://www.compareschoolrankings.org/pdf/ontario-elementary-school-rankings-2025.pdf) · [高中报告](https://www.compareschoolrankings.org/pdf/ontario-secondary-school-rankings-2025.pdf)
- **学区与课程**按校注明教育局、项目和资料来源。共同区域比较同一学年的六年级小学与九年级高中普通边界，保留每块至少 2,500 平方米的交集。请按实际住址、入学年级和项目，向相应教育局核对入学资格。[约克公立教育局](https://www2.yrdsb.ca/schools-programs/school-boundaries) · [约克天主教教育局](https://locator.ycdsb.ca/schoollocator/)
- **门牌**使用 York Region 开放地址点数据，当前内置约克区 13,366 个门牌样本。[York Region Open Data](https://www.york.ca/york-region/statistics-and-data/open-data)
- **街道和底图**使用加拿大国家道路网、Natural Earth，以及由 Geofabrik 提供的安省 OpenStreetMap 地物数据。© OpenStreetMap contributors，OSM 数据适用 Open Database License。[National Road Network](https://open.canada.ca/data/en/dataset/3d282116-e556-400c-9306-ca1a3cada77f) · [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) · [Geofabrik 安省数据](https://download.geofabrik.de/north-america/canada/ontario.html) · [OpenStreetMap 署名与许可](https://www.openstreetmap.org/copyright)

## 离线使用与更新

地图、学校资料、界面和脚本都包含在 `index.html` 中。下载该文件，用现代浏览器直接打开即可离线使用。GitHub Pages 从 `main` 分支根目录发布，替换该文件并推送到 `main` 后即可更新网站。
