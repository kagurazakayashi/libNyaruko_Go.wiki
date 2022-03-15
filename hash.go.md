# ./nyacrypt/hash.go
**哈希计算**

## 编码字符串（哈希）
- `func MD5(data string) string`
 - `data` string 要进行哈希的源字符串
 - return string 哈希之后的字符串。如果失败则返回空字符串。
 - 示例: MD5("Hello, World!") -> (32) 65A8E27D8879283831B664BD8B7F0AD4

## 计算文件 MD5 编码字符串（哈希）
- `func MD5forFilePath(filepath string) (string, error)`
 - `filepath` string 要进行哈希的文档地址
 - return string 哈希之后的字符串。如果失败则返回空字符串。
 - return error 错误信息

## 计算文件 MD5 编码字符串（哈希）
- `func MD5forFile(f io.Reader) (string, error)`
 - `f` io.Reader 要进行哈希的文件
 - return string 哈希之后的字符串。如果失败则返回空字符串。
 - return error 错误信息

## 编码字符串（哈希）
- `func SHA1(data string) string`
 - `data` string 要进行哈希的源字符串
 - return string 哈希之后的字符串。如果失败则返回空字符串。
 - 示例: SHA1("Hello, World!") -> (40) 0a0a9f2a6772942557ab5355d76af442f8f65e01

## 编码字符串（哈希）
- `func SHA256(data string) string`
 - `data` string 要进行哈希的源字符串
 - return string 哈希之后的字符串。如果失败则返回空字符串。
 - 示例: SHA256("Hello, World!") -> (64) dffd6021bb2bd5b0af676290809ec3a53191dd81c7f70a4b28688a362182986f

## 编码字符串（哈希）
- `func SHA512(data string) string`
 - `data` string 要进行哈希的源字符串
 - return string 哈希之后的字符串。如果失败则返回空字符串。
 - 示例: SHA512("Hello, World!") -> (128) 374d794a95cdcfd8b35993185fef9ba368f160d8daf432d08ba9f1ed1e5abe6cc69291e0fa2fe0006a52570ef18c19def4e617c33ce52ef0a6e5fbe318cb0387

## 编码字符串（哈希）
- `func HMAC(mode int16, key string, data string) string`
 - `mode` int16  基础哈希模式 1:SHA1, 5:MD5, 256:SHA256, 512:SHA512
 - `data` string 要进行哈希的源字符串
 - `key`  string 哈希所需的密钥
 - return string 哈希之后的字符串。如果失败则返回空字符串。
 - 示例: HMAC(5, 123456, "Hello, World!") -> (32) 999a53e606cb7d95681e2004db63ef77

## 指定哈希算法
- `func hashMode(mode int16) func() hash.Hash`
 - `mode` int16  哈希模式 1:SHA1, 5:MD5, 256:SHA256, 512:SHA512
 - return func() hash.Hash 哈希函数

## 哈希编码
- `func hashEncode(mode int16, data string) string`
 - `mode` int16  哈希模式 1:SHA1, 5:MD5, 256:SHA256, 512:SHA512
 - `data` string 要进行哈希的源字符串
 - return string 哈希之后的字符串，如果失败则返回空字符串。

