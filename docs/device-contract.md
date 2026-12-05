# 设备来件

计数器、流量计、阀组分别发送 JSON 行。fix 含 station、port、meter、hoseMl、session；valve 含 manifold、port、phase、monotonicMs；flow 含 meter、beginMs、endMs、volumeMl、quality，quality 为 known、invalid 或 missing；count 含 meter、fromMs、toMs、litres、particles、warm；rack 含 cart、stations、meter、session；localTick 含 boot、monotonicMs 和参考 UTC 毫秒。flow 的时间范围采用左闭右开，体积为该段累计值。阀组拒绝与实际设备代次不符的命令，仅上报当前阀位，无历史命令表。互校记录限定粒径箱和日期。资料使用合成颗粒，只用于空包装试验。

终端连接本机 TCP 接收端。每条来件采用 UTF-8 JSON，行末为 LF，外层字段为 kind 和 body。TCP 分块与消息边界独立，同一次连接可以传送多条来件。现场不同设备各自连接；示例文件合并记录了多个来件来源，文件行序表示记录顺序。现场配置取自 `fixtures/site.json`。合成数据不依赖外部服务。

requests 记录两位使用者已报的粒径箱、拟用计数器和现场窗口。cartMoves 是合成车架的换点持续时间。

reference 报所装计数器、适用粒径与实际现场校验时点。valve 的开确认与 count 汇总的原始采集不是同一个事件。旧机每帧包含整段区间标记，新机的 read 回复还可以让接收者按序号取到仍保留的细分消息。来件作为采集状态的事实；技师的新预约与本次分析批须由真实业务操作创建。

alternateValve 记录主阀可调的后窗管口及实际能力。采样监护人可分别接受某粒径箱，其他箱应保留未完成原因。一个参考头不能同时装给两台。旧机的汇总覆盖整个已报区间。
