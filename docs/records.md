# 来源资料

每个资料类型对应 `fixtures/` 下同名的 UTF-8 JSON 文件。顶层是记录数组，`id` 是这份来源资料内的行号。
文件中的时间字符串如果含 `Z` 则使用 UTC，其他完整时刻含本地偏移。资料保留各来源分别报告的事实，某个来源版本可能先于另一个来源取得。
不同来源的业务字段按下表对应。空值表示该记录未提供该字段。

| 文件 | 字段说明 |
| --- | --- |
| `tank.json` | capacityKg 是罐的物理容量，waterExcludedKg 是计量员填报的净货量 |
| `book.json` | book 是监管账册类型，owner 是货主，origin 对应入罐批号 |
| `order.json` | requestKg 是车单申报量，departure 是称量处打出的离场凭证编号 |
| `notice.json` | ref 是申报编号，revision 是来源修订序号，kind 为结转回执或称量复核 |
