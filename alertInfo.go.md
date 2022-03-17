# ./nyahttphandle/alertInfo.go
**提示信息 JSON 模板**

## 受支持的语言列表
- `func AlertinfoLanguageList() []string`
 - return []string 语言码数组

## 获取可以直接用于返回客户端的消息 JSON 模板
- `func AlertInfoJson(w http.ResponseWriter, languageID int, massageID int) []byte`
 - `languageID` int    语言 ID
 - `massageID`  int    信息 ID
 - return       string 取出的文本
 - 示例：配置文件第一行为 `id,en,chs`, 第二行为 `200,OK,成功` 时：
 - AlertInfoJson(1, 200) -> {"code":"200","msg":"OK"}

## 获取可以直接用于返回客户端的消息 JSON 模板，并可以附带一个自定义键值
- `func AlertInfoJsonKV(w http.ResponseWriter, languageID int, massageID int, key string, value interface{}) []byte`
 - `languageID` int    语言 ID
 - `massageID`  int    信息 ID
 - `key`        string 自定义键
 - `value`      string 自定义值
 - return       string 取出的文本
 - 示例：配置文件第一行为 `id,en,chs`, 第二行为 `200,OK,成功` 时：
 - AlertInfoJsonKV(1, 200, "token", "1145141919810") -> {"code":"1001","msg":"OK","token":"1145141919810"}

## 创建 JSON 模板的基本信息
- `func alertInfoJsonGenMap(languageID int, massageID int) (int, map[string]interface{})`
 - `languageID` int 语言 ID
 - `massageID`  int 信息 ID
 - return map[string]string 待生成 JSON 的字典

## 将待生成 JSON 的字典生成为 JSON 字节
- `func alertInfoJsonGenJson(jsonMap map[string]interface{}) []byte`
 - `jsonMap` map[string]string 待生成 JSON 的字典
 - return    []byte            JSON 字节

## 取出信息文本
- `func alertInfoGet(languageID int, massageID int) (int, string)`
 - `languageID` int    语言 ID
 - `massageID`  int    信息 ID
 - return       string 取出的文本
 - 示例：配置文件第一行为 `id,code,en,chs`, 第二行为 `200,OK,成功` 时：
 - alertInfoGet(1, 200) -> "OK"

## 识别双引号转义
- `func alertInfoSub(line string) []string`
 - `line` string   CSV 单行字符串
 - return []string 本行中每列的文本数据
 - 示例: 100,"Hello, ""World""!","你好，“世界”！"
 - -> ['100', 'Hello, "World"!', '你好，“世界”！']

