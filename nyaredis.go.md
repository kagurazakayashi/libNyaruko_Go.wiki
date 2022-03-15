# ./nyaredis/nyaredis.go
**Redis 数据库操作**

## 创建新的 NyaRedis 实例
- `func New(configJsonString string) *NyaRedis`
 - `configJsonString` string 配置 JSON 字符串
 - 从配置 JSON 文件中取出的本模块所需的配置段落 JSON 字符串
 - 示例配置数值参考 config.template.json
 - 本模块所需配置项: redis_addr, redis_port, redis_pwd, redis_db
 - return NyaRedis 新的 NyaRedis 实例
 - 下一步使用 `Error()` 或 `ErrorString()` 检查是否有错误

## 关闭数据库连接
- `func (p *NyaRedis) Close()`

## 获取上一次操作时可能产生的错误
- `func (p *NyaRedis) Error() error`
 - return error 如果有错误，返回错误对象，如果没有错误返回 nil

## 获取上一次操作时可能产生的错误信息字符串
- `func (p *NyaRedis) ErrorString() string`
 - return string 如果有错误，返回错误描述字符串，如果没有错误返回空字符串

## 向数据库中添加字符串数据
- `func (p *NyaRedis) SetString(key string, val string, options ...OptionConfig) bool`
 - `key`  string 数据名称
 - `val`  string 数据内容
-   `options` ...OptionConfig 可选配置，运行 `Option_*` 函数输入
  - `autoDelete` int 数据条目的超时时间(秒)，缺省 `0` (不限时)
 - return bool 操作是否成功，若不成功可使用 `Error()` 或 `ErrorString()` 获取错误信息

## 从数据库中取出字符串值
- `func (p *NyaRedis) GetString(key string, options ...OptionConfig) string`
 - `key`  string 数据名称
 - `options` ...OptionConfig 可选配置，运行 `Option_*` 函数输入
  - `isDelete` bool 是否在查找完成后删除此条目，默认值 `false`
 - return string 取出的字符串。如果不成功则返回空字符串，可使用 `Error()` 或 `ErrorString()` 检查是否发生错误或获取错误信息

## 从数据库中批量取出字符串值
- `func (p *NyaRedis) GetStringAll(keyPattern string, options ...OptionConfig) map[string]string`
 - `keyPattern` string 数据名称(包含通配符 `*`, 例如 `prefix*` )
 - `options` ...OptionConfig 可选配置，运行 `Option_*` 函数输入
  - `isDelete`    bool 是否在查找完成后删除此条目，默认值 `false`
  - `isErrorStop` bool 在批量操作中是否遇到错误就停止，否则忽略错误，会记录最近一次错误，默认值 `false`
 - return map[string]string 取出的数据键值字典。如果不成功则返回空字典，可使用 `Error()` 或 `ErrorString()` 检查是否发生错误或获取错误信息

## 按照通配符字符串获取键名称列表
- `func (p *NyaRedis) Keys(keyPattern string) []string`
 - `keyPattern` string 数据名称(包含通配符 `*`, 例如 `prefix*` )
-   return 取出的键名字符串数组。如果不成功则返回空数组，可使用 `Error()` 或 `ErrorString()` 检查是否发生错误或获取错误信息

## 删除数据
- `func (p *NyaRedis) Delete(keys []string, options ...OptionConfig) error`
 - `keys` []string 要删除的数据名称数组（可删除多条）
 - `options` ...OptionConfig 可选配置，运行 `Option_*` 函数输入
  - `isErrorStop` bool 在批量操作中是否遇到错误就停止，否则忽略错误，会记录最近一次错误，默认值 `false`
 - return bool 操作是否成功，只要批量操作中有一次失败即为 false ，若不成功可使用 `Error()` 或 `ErrorString()` 获取错误信息

## 根据通配符数据名称删除数据
- `func (p *NyaRedis) DeleteMulti(keyPattern string, options ...OptionConfig) bool`
 - `keyPattern` string 数据名称(包含通配符 `*`, 例如 `prefix*` )
 - `options` ...OptionConfig 可选配置，运行 `Option_*` 函数输入
  - `isErrorStop` bool 在批量操作中是否遇到错误就停止，否则忽略错误，会记录最近一次错误，默认值 `false`
 - return bool 操作是否成功，只要批量操作中有一次失败即为 false ，若不成功可使用 `Error()` 或 `ErrorString()` 获取错误信息

