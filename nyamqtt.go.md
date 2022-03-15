# ./nyamqtt/nyamqtt.go
**MQTT 客户端**

## MQTT 连接状态发生变化时触发
- `func (p *NyaMQTT) SetNyaMQTTStatusHandler(handler NyaMQTTStatusHandler)`
 - `status` int8  连接状态:
 - -2 正在重新连接
 - -1 连接丢失
 -  1 已连接
 -  2 将要连接
 - return   error 可能遇到的错误
- type NyaMQTTStatusHandler func(status int8, err error)
- 

## MQTT 收到新消息时触发
- `func (p *NyaMQTT) SetNyaMQTTSMessageHandler(handler NyaMQTTSMessageHandler)`
 - `topic`   string 主题名称
 - `message` string 收到的消息文本收到的消息文本
- type NyaMQTTSMessageHandler func(topic string, message string)
- 

## 创建新的 NyaMQTT 实例
- `func New(configJsonString string, statusHandler NyaMQTTStatusHandler, messageHandler NyaMQTTSMessageHandler) *NyaMQTT`
 - `configJsonString` string 配置 JSON 字符串
 - 从配置 JSON 文件中取出的本模块所需的配置段落 JSON 字符串
-   示例配置数值参考 config.template.json
 - 本模块所需配置项: mqtt_addr, mqtt_port
 - 本模块所需可选配置项: mqtt_client, mqtt_user, mqtt_pwd, mqtt_qos, mqtt_retained
 - `statusHandler`  NyaMQTTStatusHandler   代理方法,见该方法的注释
 - `messageHandler` NyaMQTTSMessageHandler 代理方法,见该方法的注释
-   return *NyaMQTT 新的 NyaMQTT 实例
 - 下一步使用 `Error()` 或 `ErrorString()` 检查是否有错误

## 从加载的配置文件中加载配置
- `func loadConfig(confCMap cmap.ConcurrentMap, key string) (string, error)`
 - `confCMap` cmap.ConcurrentMap 加载的配置文件字典
 - `key`      string             配置名称
 - return     string             配置内容
 - return     error              可能遇到的错误

## 将 int 转换为 Bytes
- `func IntToBytes(n int) []byte`
 - `n`    int    整数
 - return []byte 字节数组

## 获取上一次操作时可能产生的错误
- `func (p *NyaMQTT) Error() error`
 - return error 如果有错误，返回错误对象，如果没有错误返回 nil

## 获取上一次操作时可能产生的错误信息字符串
- `func (p *NyaMQTT) ErrorString() string`
 - return string 如果有错误，返回错误描述字符串，如果没有错误返回空字符串

## 订阅主题
- `func (p *NyaMQTT) Subscribe(topic string, options ...OptionConfig) bool`
 - `topic`   string       主题名称
 - `options` ...OptionConfig 可选配置，运行 `Option_*` 函数输入
  - `qos` byte 0只管发即可 1至少一次 2保证相同的消息只接收一条
 - 此处支持的可选配置: qos
 - `bool` 订阅是否成功，如果未成功使用 `Error()` 或 `ErrorString()` 检查是否有错误

## 批量订阅主题
- `func (p *NyaMQTT) SubscribeMulti(topics []string, options ...OptionConfig) bool`
 - `topics`  string       主题名称列表
 - `options` ...OptionConfig 可选配置，运行 `Option_*` 函数输入
  - `qos` byte 0只管发即可 1至少一次 2保证相同的消息只接收一条
  - `isErrorStop` bool 在批量操作中是否遇到错误就停止
 - return    bool         订阅是否成功，如果未成功使用 `Error()` 或 `ErrorString()` 检查是否有错误

## 退订主题
- `func (p *NyaMQTT) Unsubscribe(topic string) bool`
 - `topic` string 主题名称
 - return  bool   主题是否退订成功，如果未成功使用 `Error()` 或 `ErrorString()` 检查是否有错误

## 批量退订主题
- `func (p *NyaMQTT) UnsubscribeMulti(topics []string) bool`
 - `topics` string 主题名称列表
 - return   bool   主题是否退订成功，如果未成功使用 `Error()` 或 `ErrorString()` 检查是否有错误

## 发送消息
- `func (p *NyaMQTT) Publish(topic string, text string, options ...OptionConfig) bool`
 - `topic`   string 发送到哪个主题
 - `text`    string 要发送的文本内容
 - `options` ...OptionConfig 可选配置，运行 `Option_*` 函数输入
  - `qos` byte 0只管发即可 1至少一次 2保证相同的消息只接收一条
  - `retained` bool 表示 MQTT 服务器要保留这次推送的信息，如果有新的订阅者出现，就会把这消息推送给它（持久化推送）
 - 此处支持的可选配置: qos, retained
 - return    bool   是否发送成功，如果未成功使用 `Error()` 或 `ErrorString()` 检查是否有错误

## 批量发送消息
- `func (p *NyaMQTT) PublishMulti(topicAndTexts map[string]string, options ...OptionConfig) bool`
 - `topicAndTexts` map[string]string 主题名称:要发送的文本内容 字典
 - `options` OptionConfig 可选配置,见上方该配置项的注释
 - 此处支持的可选配置: qos, retained
 - return bool 是否发送成功，如果未成功使用 `Error()` 或 `ErrorString()` 检查是否有错误

## 断开与 MQTT 服务器的连接
- `func (p *NyaMQTT) Close(waitTime uint)`
 - `waitTime` uint 断开等待时间(毫秒)，为了安全断开建议设置

