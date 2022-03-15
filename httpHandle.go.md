# ./nyahttphandle/httpHandle.go
**HTTP 服务器**

## 初始化 HTTP 服务器
- `func Init(confstr string, handlers ...func(http.ResponseWriter, *http.Request)) error`
 - `confstr` string 配置 JSON 字符串
 - `handlers` ...func(http.ResponseWriter, *http.Request) HTTP 收取回调

