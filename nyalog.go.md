# ./nyalog/nyalog.go
**日志输出和记录**

## 向终端输出日志
- `func Log(level LogLevel, obj ...interface{})`
 - `level` LogLevel 日志等级
 - `obj` ...interface{} 要输出的变量（会自动尝试转换成字符串）
 - 日志输出示例: "[E 2022-03-11 15:04:05 main.main:18] ERROR"

## 用于调试时快速找到临时性输出，以紫色底色输出
- `func LogD(obj ...interface{})`
 - `obj` ...interface{} 要输出的变量（会自动尝试转换成字符串）

## 向终端输出日志，并将日志内容写入到文件，路径为 `当前运行文件.log` 。
- `func LogF(level LogLevel, obj ...interface{})`
 - `level` LogLevel 日志等级
 - `obj` ...interface{} 要输出的变量（会自动尝试转换成字符串）

## 向终端输出日志，并将日志内容写入到指定自定义文件。
- `func LogFF(level LogLevel, path string, obj ...interface{})`
 - `level` LogLevel 日志等级
 - `path`  string   日志文件路径
 - `obj` ...interface{} 要输出的变量（会自动尝试转换成字符串）

## 向终端输出日志，根据日志等级自动决定输出颜色
- `func LogC(level LogLevel, obj ...interface{})`
 - `level` LogLevel 日志等级
 - `obj` ...interface{} 要输出的变量（会自动尝试转换成字符串）

## 向终端输出日志，并指定输出颜色
- `func LogCC(level LogLevel, color ConsoleColor, obj ...interface{})`
 - `level` LogLevel     日志等级
 - `color` ConsoleColor 文本颜色
 - `obj` ...interface{} 要输出的变量（会自动尝试转换成字符串）

## 向终端输出日志，并指定输出前景颜色和背景颜色
- `func LogCCC(level LogLevel, color ConsoleColor, backgroundColor ConsoleColor, obj ...interface{})`
 - `level`           LogLevel     日志等级
 - `color`           ConsoleColor 文本颜色
 - `backgroundColor` ConsoleColor 文本底色
 - `obj` ...interface{} 要输出的变量（会自动尝试转换成字符串）

## 日志输出前缀
- `func logPrefix(level LogLevel) string`
 - `level` LogLevel 日志等级
 - return  []string 前缀字符串单元数组
 - [日志等级字符, 日期时间, 函数名称:行号]

## 将泛类型数组转换为字符串数组
- `func interfaceArray2StringArray(objs []interface{}) []string`
 - `objs` []interface{} 泛类型数组
 - return []string      字符串数组

## 获取当前代码行号、函数名称
- `func logFuncInfo() string`
 - return string 函数名称:行号

## 将各种数据类型转换为字符串
- `func ToString(v interface{}) string`
 - `v`    interface{} 字符串、字节、数字，以及包含上述值的数组
 - return string      zhuanhuanh

## 格式化 JSON ，优化输出的易读性
- `func formatJSON(data string) string`
 - `data` string 源 JSON 字符串
 - return string 美化后的 JSON 字符串

## 设置和获取当前时区。
- `func GetTimeZone(zone string, fixedZone int) (timeZoneN *time.Location, err error)`
 - 优先判断`zone`是否为""
 - `zone`     string 时区字符串，如 "Asia/Shanghai" 。提供空字符串则采用变量 timeZoneDefaultName 。
 - `fixedZone` int    根据 CST 加减小时数补偿，范围 -12 ~ 12 ，提供超范围数值则采用变量 timeZoneDefaultFixed 。该项只在从系统获取 zone 失败后有效。
 - return *time.Location 时区对象

## 从时间戳获取当前时间字符串
- `func timeStamp2timeString(timestamp int64) string`
 - `timestamp` int64  纳秒时间戳，如果为 0 则提供当前时间字符串
 - return      string 时间字符串，格式 `yyyy-MM-dd HH:mm:ss`

