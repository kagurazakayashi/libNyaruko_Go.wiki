# ./nyasql/nyasql.go
**SQL 语句生成器**

## 转义清理敏感字符
- `func clear(data string, mode int8) string`
 - data string 要检测的字符串
 - mode int8   遇到敏感字符时: -1删除 0返回空字符串 1加入转义字符`\` 2加入一个相同字符
 - return 添加转义字符后的字符串
- 示例: fmt.Println(clear("a\"aa\"", 1)) -> a\"aa\"

## 在字符串左右添加引号，并转义已有引号
- `func quotationMark(data string, addChar string) string`
 - data   string 要处理的字符串
 - return string 处理后的字符串

## 合成条件语句 WHERE 单元 的可选参数
- `func SqlWhereOption_compare(v []string) SqlWhereOptionT`
- type SqlWhereOption struct {
- compare  []string  比较时使用的符号
- relation []string  条件之间的关系
- }
- type SqlWhereOptionT func(*SqlWhereOption)
- 

## 条件表达式生成
- `func SqlWHERE(table string, condition map[string]string, options ...SqlWhereOptionT) string`
 - `table`     string 数据表名称
 - `condition` string 要处理的键值字典
 - `options`   ...SqlWhereOptionT 可选配置，运行 `SqlWhereOption_*` 函数输入
  - `compare` []string 比较时使用的符号，缺省为 ["="] 。数组长度只有 1 时，所有表达式都用此符号；数组长度等于输入字典长度时，则视为每个表达式单独决定。
  - `relation` []string 条件之间的关系，缺省为 ["AND"] 。
 - return string 生成的 SQL 语句片段
- 示例: fmt.Println(SqlWHERE("table1", map[string]string{"aaa": "111", "bbb": "222"}))
 - -> WHERE `table1`.`aaa`="111" AND `table1`.`bbb`="222"

## 插入表达式生成
- `func SqlINSERT(table string, data map[string]string) string`
 - `table` string 数据表名称
 - `data`  string 要插入的键值字典
 - return  string 生成的 SQL 语句片段
- 示例: fmt.Println(SqlINSERT("table1", map[string]string{"aaa": "111", "bbb": "222"}))
 - -> INSERT INTO `table1` (`aaa`,`bbb`) VALUES ("111","222")

## 排序表达式生成
- `func SqlORDERBY(column []string, isDESC []bool) string`
 - `column` []string 要进行排序的列名
 - `isDESC` []bool   是否降序排列: true:降序(从大到小), false:升序(从小到大)。数组长度只有 1 时，所有排序方式都为它；数组长度等于输入数组长度时，则视为每个表达式单独决定。
 - return   string 生成的 SQL 语句片段
- 示例: fmt.Println(SqlORDERBY([]string{"column1", "column2"}, []bool{true}))
- -> ORDER BY `column1` DESC, `column2` DESC

## 删除表达式生成
- `func SqlDELETE(table string) string`
 - `table` string 数据表名称
 - return  string 生成的 SQL 语句片段
- 示例: fmt.Println(SqlDELETE("table1"))
- -> DELETE FROM `table1`

## 结束 SQL 语句
- `func SqlEnd(sqlCmd []string) []string`
 - `sqlCmd` string SQL 语句
 - return 结束的 SQL 语句

