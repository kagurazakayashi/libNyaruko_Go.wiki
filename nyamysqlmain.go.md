# ./nyamysql/nyamysqlmain.go
**MySQL 数据库操作**

## 创建新的 NyaMySQL 实例
- `func New(configJsonString string) *NyaMySQL`
 - `configJsonString` string 配置 JSON 字符串
 - 从配置 JSON 文件中取出的本模块所需的配置段落 JSON 字符串
-   示例配置数值参考 config.template.json
 - 本模块所需配置项: mysql_addr, mysql_port, mysql_db, mysql_user, mysql_pwd
-   return *NyaMySQL 新的 NyaMySQL 实例
 - 下一步使用 `Error()` 或 `ErrorString()` 检查是否有错误

## 运行 SQL 语句
- `func (p *NyaMySQL) SqlExec(sqlCmd string) int64`
 - 请先对要运行的语句进行安全检查。建议使用 nyasql 生成 SQL 语句
 - `sqlCmd` string 要运行的 SQL 语句
 - return   int64  如果是插入操作返回 -1 表示失败

## 获取上一次操作时可能产生的错误
- `func (p *NyaMySQL) Error() error`
 - return error 如果有错误，返回错误对象，如果没有错误返回 nil

## 获取上一次操作时可能产生的错误信息字符串
- `func (p *NyaMySQL) ErrorString() string`
 - return string 如果有错误，返回错误描述字符串，如果没有错误返回空字符串

## 断开与数据库的连接
- `func (p *NyaMySQL) Close()`

