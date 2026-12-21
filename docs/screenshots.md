# 演示截图索引（62 张，1440×900）

所有截图由本次构建的 35 个可执行文件（Delphi 37 与 Lazarus 4.8）在 `--mode=raster --theme=learn` 下运行产生，原始 PNG 经 `png2jpg` 质量 50 压缩为 JPG 后入库，逐张核对尺寸均为 1440×900。截图文件位于 `demos/screenshots/`。

## Delphi 套件：图表演示（16 张）

- `delphi_chart_280_Chart_Overview.jpg` — 280 总览：四张卡片共用一个 TChart 门面，页眉列印已注册图表类型清单。
- `delphi_chart_281_Chart_Trends.jpg` — 281 趋势、缺口与堆叠：缺失样本、平滑与阶梯曲线、堆叠带、密集的圆环标签。
- `delphi_chart_282_Chart_Distribution.jpg` — 282 分布与不确定性：直方图、四组箱线图、二维误差棒估计、两簇数值散点。
- `delphi_chart_283_Chart_Classifier.jpg` — 283 分类器证据：ROC 曲线、混淆矩阵热图、各类别精确率/召回率/F1 分组柱。
- `delphi_chart_284_Chart_Financial.jpg` — 284 金融视图：OHLC 蜡烛与均线、堆叠成交量、围绕基准的权益带、负回撤面积。
- `delphi_chart_285_Chart_Dashboard.jpg` — 285 十一宫格：十一种平面图表各占一格真实 TChart，第十二格是一块说明牌。
- `delphi_chart_286_Chart_ThemeLab.jpg` — 286 主题实验室：30 套主题注册表的视觉证明，三张图加一块审计面板随主题联动。
- `delphi_chart_287_Chart_StressLab.jpg` — 287 密集数据压力实验室：四组大样本数据走同一图表门面，页脚给出实测渲染耗时。
- `delphi_chart_288_Chart_AnalyticsLab.jpg` — 288 分析工作台：收入对计划、队列留存、渠道构成、延迟分位数。
- `delphi_chart_289_Chart_Solid3D.jpg` — 289 立体 3D 画廊：轴测立体装饰器，每个系列绘制正面与偏移的顶面/侧面。
- `delphi_chart_290_Chart_Depth3D.jpg` — 290 深度 3D 画廊：Z 作为真实数据维度的深度投影。
- `delphi_chart_291_Chart_Effects2D.jpg` — 291 2D 效果画廊：六种平面效果系列。
- `delphi_chart_292_Chart_Effects3D.jpg` — 292 3D 效果画廊：四种深度效果系列，复用斜投影但改变标记造型。
- `delphi_chart_293_Chart_Effects2D_More.jpg` — 293 2D 效果画廊 II：小提琴分布、加权桑基带、径向旭日层级、坡度/棒棒糖等。
- `delphi_chart_294_Chart_Effects2D_Flow.jpg` — 294 2D 效果画廊 III：排名变化、无重叠样本、六边形密度分箱、多轴剖面。
- `delphi_chart_295_Chart_Effects3D_More.jpg` — 295 3D 效果画廊 II：实心矩阵体素、填充瀑布帘、拉伸圆环、3D 金字塔等。

## Delphi 套件：ScriptChart 296 分页（14 张）

- `delphi_scriptchart_296_01_flow_td.jpg` — 01 订单履约（flowchart TD）：菱形判定、圆柱数据、subgraph、边标签、note 备注。
- `delphi_scriptchart_296_02_userflow_lr.jpg` — 02 新手引导路径（userflow LR）：圆角节点、粗边与点线边、回路路由。
- `delphi_scriptchart_296_03_shapes.jpg` — 03 节点剪影大全（block TD）：九种形状与链式边。
- `delphi_scriptchart_296_04_pipeline_block.jpg` — 04 媒体流水线（block LR）：& 扇入扇出、<--> 双向边、圆柱节点。
- `delphi_scriptchart_296_05_cjk_diagram.jpg` — 05 中文标签流程图（flowchart TD）：CJK 标签与说明备注。
- `delphi_scriptchart_296_06_chart_combo.jpg` — 06 收入轨迹（chart）：柱 + 线 + 标记点 + 参考线 + 注释 + 分类轴。
- `delphi_scriptchart_296_07_chart_stacked.jpg` — 07 渠道贡献（stacked bar）：堆叠柱、堆叠分组、分类轴、参考线。
- `delphi_scriptchart_296_08_chart_pie.jpg` — 08 投资组合构成（pie / donut）：起始角、百分比标签、外置图例。
- `delphi_scriptchart_296_09_chart_scatter.jpg` — 09 延迟与载荷（scatter / line）：散点、连线、标记大小、线性轴。
- `delphi_scriptchart_296_10_chart_log.jpg` — 10 请求量跨越五个数量级（line）：log10 轴、刻度控制、整数格式。
- `delphi_scriptchart_296_11_chart_heatmap.jpg` — 11 时段与地区活跃度（heatmap）：长表数据、渐变停靠点、打印单元格数值。
- `delphi_scriptchart_296_12_chart_csv.jpg` — 12 从 CSV 文件读营收（data: file）：CSV 读取、中文表头、相对路径；4 行 2 序列，STATUS=OK。
- `delphi_scriptchart_296_13_chart_warnings.jpg` — 13 容错（warnings）：未知列名、未知类型、未知关键字共 3 条警告，仍然完成出图。
- `delphi_scriptchart_296_14_cjk_chart.jpg` — 14 中文图表文档（CJK）：脚本侧主题、分类轴、内置图例。

## Lazarus 套件：图表演示（18 张）

- `lazarus_chart_280_Chart_Overview.jpg` — 280 总览：四张卡片共用一个 TChart 门面，页眉列印已注册图表类型清单（LCL 版）。
- `lazarus_chart_281_Chart_Trends.jpg` — 281 趋势、缺口与堆叠：缺失样本、平滑与阶梯曲线、堆叠带、密集的圆环标签（LCL 版）。
- `lazarus_chart_282_Chart_Distribution.jpg` — 282 分布与不确定性：直方图、四组箱线图、二维误差棒估计、两簇数值散点（LCL 版）。
- `lazarus_chart_283_Chart_Classifier.jpg` — 283 分类器证据：ROC 曲线、混淆矩阵热图、各类别精确率/召回率/F1 分组柱（LCL 版）。
- `lazarus_chart_284_Chart_Financial.jpg` — 284 金融视图：OHLC 蜡烛与均线、堆叠成交量、围绕基准的权益带、负回撤面积（LCL 版）。
- `lazarus_chart_285_Chart_Dashboard.jpg` — 285 十一宫格：十一种平面图表各占一格真实 TChart，第十二格是一块说明牌（LCL 版）。
- `lazarus_chart_286_Chart_ThemeLab.jpg` — 286 主题实验室：30 套主题注册表的视觉证明，三张图加一块审计面板随主题联动（LCL 版）。
- `lazarus_chart_287_Chart_StressLab.jpg` — 287 密集数据压力实验室：四组大样本数据走同一图表门面，页脚给出实测渲染耗时（LCL 版）。
- `lazarus_chart_288_Chart_AnalyticsLab.jpg` — 288 分析工作台：收入对计划、队列留存、渠道构成、延迟分位数（LCL 版）。
- `lazarus_chart_289_Chart_Solid3D.jpg` — 289 立体 3D 画廊：轴测立体装饰器，每个系列绘制正面与偏移的顶面/侧面（LCL 版）。
- `lazarus_chart_290_Chart_Depth3D.jpg` — 290 深度 3D 画廊：Z 作为真实数据维度的深度投影（LCL 版）。
- `lazarus_chart_291_Chart_Effects2D.jpg` — 291 2D 效果画廊：六种平面效果系列（LCL 版）。
- `lazarus_chart_292_Chart_Effects3D.jpg` — 292 3D 效果画廊：四种深度效果系列，复用斜投影但改变标记造型（LCL 版）。
- `lazarus_chart_293_Chart_Effects2D_More.jpg` — 293 2D 效果画廊 II：小提琴分布、加权桑基带、径向旭日层级、坡度/棒棒糖等（LCL 版）。
- `lazarus_chart_294_Chart_Effects2D_Flow.jpg` — 294 2D 效果画廊 III：排名变化、无重叠样本、六边形密度分箱、多轴剖面（LCL 版）。
- `lazarus_chart_295_Chart_Effects3D_More.jpg` — 295 3D 效果画廊 II：实心矩阵体素、填充瀑布帘、拉伸圆环、3D 金字塔等（LCL 版）。
- `lazarus_chart_296_ScriptChart_Overview.jpg` — 296 ScriptChart 总览窗口主界面（`--auto` 单张截图）。
- `lazarus_chart_297_Chart_CameraLab.jpg` — 297 Chart Camera Lab（仅 Lazarus 套件）：一条相机记录、两种镜头（pie3dproj 30° 与 78°）、一个 donut3dproj 剖切和一行 gauge3dproj 仪表。

## Lazarus 套件：ScriptChart 296 分页（14 张）

- `lazarus_scriptchart_296_01_flow_td.jpg` — 01 订单履约（flowchart TD）：菱形判定、圆柱数据、subgraph、边标签、note 备注（LCL 版）。
- `lazarus_scriptchart_296_02_userflow_lr.jpg` — 02 新手引导路径（userflow LR）：圆角节点、粗边与点线边、回路路由（LCL 版）。
- `lazarus_scriptchart_296_03_shapes.jpg` — 03 节点剪影大全（block TD）：九种形状与链式边（LCL 版）。
- `lazarus_scriptchart_296_04_pipeline_block.jpg` — 04 媒体流水线（block LR）：& 扇入扇出、<--> 双向边、圆柱节点（LCL 版）。
- `lazarus_scriptchart_296_05_cjk_diagram.jpg` — 05 中文标签流程图（flowchart TD）：CJK 标签与说明备注（LCL 版）。
- `lazarus_scriptchart_296_06_chart_combo.jpg` — 06 收入轨迹（chart）：柱 + 线 + 标记点 + 参考线 + 注释 + 分类轴（LCL 版）。
- `lazarus_scriptchart_296_07_chart_stacked.jpg` — 07 渠道贡献（stacked bar）：堆叠柱、堆叠分组、分类轴、参考线（LCL 版）。
- `lazarus_scriptchart_296_08_chart_pie.jpg` — 08 投资组合构成（pie / donut）：起始角、百分比标签、外置图例（LCL 版）。
- `lazarus_scriptchart_296_09_chart_scatter.jpg` — 09 延迟与载荷（scatter / line）：散点、连线、标记大小、线性轴（LCL 版）。
- `lazarus_scriptchart_296_10_chart_log.jpg` — 10 请求量跨越五个数量级（line）：log10 轴、刻度控制、整数格式（LCL 版）。
- `lazarus_scriptchart_296_11_chart_heatmap.jpg` — 11 时段与地区活跃度（heatmap）：长表数据、渐变停靠点、打印单元格数值（LCL 版）。
- `lazarus_scriptchart_296_12_chart_csv.jpg` — 12 从 CSV 文件读营收（data: file）：CSV 读取、中文表头、相对路径；4 行 2 序列，STATUS=OK（LCL 版）。
- `lazarus_scriptchart_296_13_chart_warnings.jpg` — 13 容错（warnings）：未知列名、未知类型、未知关键字共 3 条警告，仍然完成出图（LCL 版）。
- `lazarus_scriptchart_296_14_cjk_chart.jpg` — 14 中文图表文档（CJK）：脚本侧主题、分类轴、内置图例（LCL 版）。
