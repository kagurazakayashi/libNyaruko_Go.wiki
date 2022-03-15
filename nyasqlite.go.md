# ./nyasqlite/nyasqlite.go
**SQLite 数据库操作**

## 创建新的 NyaSQLite 实例
- `func New(configJsonString string) *NyaSQLite`
 - `configJsonString` string 配置 JSON 字符串
 - 从配置 JSON 文件中取出的本模块所需的配置段落 JSON 字符串
 - 示例配置数值参考 config.template.json
 - 本模块所需配置项: sqlite_ver, sqlite_file
 - return *NyaSQLite 新的 NyaSQLite 实例
 - 下一步使用 `Error()` 或 `ErrorString()` 检查是否有错误

## 运行 SQL 语句
- `func (p *NyaSQLite) SqlExec(sqlCmd string) int64`
 - 请先对要运行的语句进行安全检查。建议使用 nyasql 生成 SQL 语句
 - `sqlCmd` string 要运行的 SQL 语句
 - return   int64  数据被添加到了哪行，如果是插入操作返回 -1 表示失败

## 获取上一次操作时可能产生的错误
- `func (p *NyaSQLite) Error() error`
 - return error 如果有错误，返回错误对象，如果没有错误返回 nil

## 获取上一次操作时可能产生的错误信息字符串
- `func (p *NyaSQLite) ErrorString() string`
 - return string 如果有错误，返回错误描述字符串，如果没有错误返回空字符串

## 向SQL数据库中添加
- `func (p *NyaSQLite) SqliteAddRecord(table string, key string, val string, values string) (int64, error)`
 - 所有关键字除*以外需要用``包裹
 - `table`  string 从哪个表中查询不需要``包裹
 - `key`    string 需要添加的列，需要以,分割
 - `val`    string 与key对应的值，以,分割
 - `values` string (此项不为"",val无效)添加多行数据与key对应的值，以,分割,例(1,2),(2,3)
 - return   int64  添加行的id
 - return   error  可能发生的错误

## 断开与数据库的连接
- `func (p *NyaSQLite) Close()`

