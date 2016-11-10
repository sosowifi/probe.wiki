嗅探模块为探针数据统计，分为整体概况、实时客流、客流趋势及顾客分析 4 个菜单。

探针统计数据指标定义如下表：

|指标类型|指标名称|指标定义|
|----|----|----|
|客流指标|客流量|所探测到的经过店铺的客流数，同一客户多次经过按多次计算，以被探测到的时间间隔是否超过30分钟为判断次数的依据。|
|客流指标|客流人数|客流量去重|
|客流指标|到店量|所探测到的进入店铺的客流数，同一顾客多次进入按多次计算，以被探测到的时间间隔是否超过30分钟为判断次数的依据。|
|客流指标|到店人数|到店量去重|
|客流指标|到店率|所探测到的进入店铺的客流占到达店铺的客流的比例。|
|客流质量指标|老顾客占比|所探测到的过去半年两次或两次以上进入店铺的顾客占比。|
|客流质量指标|新顾客占比|所探测到的过去半年第一次进入店铺的顾客占比。|
|客流质量指标|来访周期|所探测到的时间段内进入店铺的顾客距离上次来店的间隔时长（新顾客不纳入计算）|
|客流质量指标|高活跃度顾客占比|距离上次来店间隔 1－7 天为高活跃度顾客|
|客流质量指标|中活跃度顾客占比|距离上次来店间隔 8－30 天为高活跃度顾客|
|客流质量指标|低活跃度顾客占比|距离上次来店间隔 31－90 天为高活跃度顾客|
|客流质量指标|沉睡顾客占比|距离上次来店间隔 91－180 天为高活跃度顾客|
|客流转化指标|驻店时长|所探测到的顾客到店的停留时长|
|客流转化指标|深访量|所探测到的进入店铺的客流中，驻店时长大于等于20分钟的顾客|
|客流转化指标|深访率|所探测到的驻店时长大于等于20分钟的客流占全部入店客流的比例|
|客流转化指标|跳出量|所探测到的驻店时长小于等于2分钟的客流量|
|客流转化指标|跳出率|所探测到的驻店时长小于等于2分钟的客流占全部入店客流的比例|

> 商家平台

## 整体概况

整体概况页统计该商家账号下的所有门店在所选时间范围内地整体嗅探数据概况。

页面顶部为日期范围选择，按天为统计粒度时可选择不超过 31 天的日期范围，按月为统计粒度时可以选择不超过 12 月的月份范围。同时提供 `7 天`、`15 天`及`30 天`的快捷时间范围按钮供用户选择。日期选择栏右侧是`导出数据`按钮，点击按钮将统计数据以 csv 格式导出。

日期选择栏下方为`关键指标`栏，分别显示`客流量`、`到店量`、`到店率`、`新老顾客比例`及`平均驻店时长（分钟）`。鼠标悬浮在各指标名称后面的`？` icon 可显示各指标的定义（定义内容如上表所示）。

![整体概况头部](http://zanpu.coding.me/probe/images/wiki/probe-sta-dash-head.png)

关键指标栏下方为门店分布散点图，支持横纵坐标自定义参数，横纵坐标可分别选择入店量、入店人数、客流量、入店率、驻店时长、来访周期、老顾客比例及新顾客比例为门店分布参数进行统计分布。选择不同参数时对应参数单位亦跟着改变，各参数单数如下表所示：

|参数|单位|
|----|----|
|入店量|人次|
|入店人数|人|
|客流量|人次|
|入店率|%|
|驻店时长|分钟|
|来访周期|天|
|老顾客比例|%|
|新顾客比例|%|

![整体概况图表](http://zanpu.coding.me/probe/images/wiki/probe-sta-dash-chart.png)

散点图下方为各门店各参数数据表格，表格上方为门店名称搜索框及列表自定义查看指标按钮，点击按钮后弹窗中可选择表格显示的参数，表格所显示各参数均可点击对应栏进行数据的升降序排列。

其中`排名变化`实现方式为：所选时间范围内所选排序参数排名较上一时间周期的排名变化，上升以绿色上三角箭头加上升位数显示，下降以红色下三角箭头加上下降位数显示。

![整体概况表格](http://zanpu.coding.me/probe/images/wiki/probe-sta-dash-table.png)

![整体概况表格-头部](http://zanpu.coding.me/probe/images/wiki/probe-sta-dash-table-head.png)

## 实时客流

实时客流页面显示当前门店的实时嗅探数据。

页面顶部为门店下拉选择框、最近更新时间（鼠标悬浮`？`显示“更新频率：1 分钟”）、导出数据按钮及关键指标栏。

关键指标栏分别显示`今日`、`昨日`及`上周同期`的客流量、到店顾客、到店率、新顾客书、老顾客数及平均驻店时长（分钟）。鼠标悬浮在各指标后`？`显示各指标定义，定义内容见本页顶部表格。

![实时客流-头部](http://zanpu.coding.me/probe/images/wiki/probe-sta-realtime-head.png)

点击门店下拉选择框下拉显示门店列表及搜索框，可在搜索框中输入关键字进行异步模糊搜索，默认选项为`全部门店`。选择具体门店后页面显示的数据为该门店下的数据。

![实时客流-下拉选择](http://zanpu.coding.me/probe/images/wiki/probe-sta-realtime-head-option.png)

关键指标栏下方为图表统计，分别以折线图图表形式展示所选门店范围各整点的统计数据，统计数据分别有：客流量、到店顾客、到店率、新顾客数及老顾客数。下面对各统计数据分别展开说明。

### 客流量

客流量统计图表以 3 条不同颜色折线图分别表示`今日`、`昨日`及`上周同期`的各整点数据。图表横坐标为整点时间点（00:00 - 23:00），纵坐标为客流人次数。其中表示`今日`的折线图根据当前实际时间显示实际折线图长度，例如用户查看数据时为上午 10:00 ，则折现图仅展现 00:00 - 10:00 客流趋势，10:00 之后无`今日`数据折线图。

![实时客流-实时客流](http://zanpu.coding.me/probe/images/wiki/probe-sta-realtime-flow.png)

### 到店顾客

到店顾客统计图表以 3 条不同颜色折线图分别表示`今日`、`昨日`及`上周同期`的各整点数据。图表横坐标为整点时间点（00:00 - 23:00），纵坐标为到店顾客人数。其中表示`今日`的折线图根据当前实际时间显示实际折线图长度，例如用户查看数据时为上午 10:00 ，则折现图仅展现 00:00 - 10:00 到店顾客趋势，10:00 之后无`今日`数据折线图。

![实时客流-到店顾客](http://zanpu.coding.me/probe/images/wiki/probe-sta-realtime-entrance.png)

### 到店率

到店率统计图表以 3 条不同颜色折线图分别表示`今日`、`昨日`及`上周同期`的各整点数据。图表横坐标为整点时间点（00:00 - 23:00），纵坐标为到店率。其中表示`今日`的折线图根据当前实际时间显示实际折线图长度，例如用户查看数据时为上午 10:00 ，则折现图仅展现 00:00 - 10:00 到店率趋势，10:00 之后无`今日`数据折线图。

![实时客流-到店率](http://zanpu.coding.me/probe/images/wiki/probe-sta-realtime-entrance-percent.png)

### 新顾客数

新顾客数统计图表以 3 条不同颜色折线图分别表示`今日`、`昨日`及`上周同期`的各整点数据。图表横坐标为整点时间点（00:00 - 23:00），纵坐标为到新顾客数。其中表示`今日`的折线图根据当前实际时间显示实际折线图长度，例如用户查看数据时为上午 10:00 ，则折现图仅展现 00:00 - 10:00 到新顾客数趋势，10:00 之后无`今日`数据折线图。

![实时客流-新顾客数](http://zanpu.coding.me/probe/images/wiki/probe-sta-realtime-new.png)

### 老顾客数

老顾客数统计图表以 3 条不同颜色折线图分别表示`今日`、`昨日`及`上周同期`的各整点数据。图表横坐标为整点时间点（00:00 - 23:00），纵坐标为到老顾客数。其中表示`今日`的折线图根据当前实际时间显示实际折线图长度，例如用户查看数据时为上午 10:00 ，则折现图仅展现 00:00 - 10:00 到老顾客数趋势，10:00 之后无`今日`数据折线图。

![实时客流-老顾客数](http://zanpu.coding.me/probe/images/wiki/probe-sta-realtime-old.png)

统计图表下方为当日详细数据表格，表头分别为时间、客流量、到店顾客、到店率、新顾客数及老顾客数，各数据均可点击表头列进行升降序排序。时间为截至当前时间为止的整点时间，表格最后一行为总计数据行。如下图所示：

![实时客流-表格](http://zanpu.coding.me/probe/images/wiki/probe-sta-realtime-table.png)

## 客流趋势

客流趋势统计页面头部为门店下拉选择框、时间范围选择框及导出数据按钮。此处的详细的功能同上方已说明，在此不做赘述。

关键指标栏分别显示客流量、到店量、日均到店量、到店率及新老顾客比例指标数据，各指标后的`？` icon 鼠标悬浮时可显示该指标的定义，定义内容见页面顶部的表格。各指标显示数据如下表：

|参数|显示数据|
|------|-------|
|客流量|客流人次及客流人数|
|到店量|到店人次及到店人数|
|日均到店量|日均到店人次及日均到店人数|
|到店率|到店率|
|新老顾客比例|新客流比例及老客流比例|

![客流趋势-头部](http://zanpu.coding.me/probe/images/wiki/probe-sta-trend-head.png)

关键指标下方统计图表，分别以图表形式统计所选门店范围在所选时间范围内的客流趋势、到店趋势、识别客流排行及客流转化漏斗。下面就各统计图表分别作说明。

### 客流趋势

![客流趋势-客流](http://zanpu.coding.me/probe/images/wiki/probe-sta-trend-flow.png)

### 到店趋势

![客流趋势-到店](http://zanpu.coding.me/probe/images/wiki/probe-sta-trend-entrance.png)

### 识别客流排行

![客流趋势-识别](http://zanpu.coding.me/probe/images/wiki/probe-sta-trend-ap.png)

### 客流转化漏斗

![客流趋势-漏斗](http://zanpu.coding.me/probe/images/wiki/probe-sta-trend-funnel.png)

## 顾客分析

### 驻店时长

![顾客分析-头部](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-stay-head.png)

#### 驻店时长趋势

![顾客分析-时长趋势](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-stay-trend.png)

#### 深访趋势

![顾客分析-深访趋势](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-stay-deep.png)

#### 跳出趋势

![顾客分析-跳出趋势](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-stay-jump.png)

![顾客分析-表格](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-stay-table.png)


### 顾客类型

![顾客类型](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-type.png)

![顾客类型-趋势](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-type-trend.png)

![顾客类型-表格](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-type-table.png)

### 来访周期

![来访周期-头部](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-circle-head.png)

![来访周期-图表](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-circle-chart.png)

![来访周期-表格](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-circle-table.png)

### 来访次数

![来访次数-图表](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-times-chart.png)

![来访次数-表格](http://zanpu.coding.me/probe/images/wiki/probe-sta-custom-times-table.png)
