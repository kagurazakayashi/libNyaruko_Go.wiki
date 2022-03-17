# ./nyacrypt/hash.go
**哈希计算**

## 计算 MD5 字符串哈希
- `func MD5String(data string, key string) string`
 - `data` string 要进行哈希的源字符串
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - 示例: MD5String("Hello, World!") -> (32) 65A8E27D8879283831B664BD8B7F0AD4

## 计算文件 MD5 哈希（基于文件路径）
- `func MD5FilePath(filePath string, key string, chunk float64) (string, error)`
 - `filePath` string 要进行哈希文件路径
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - `chunk` float64 分块读取的每块数据量(B)。其中 0 为不分块(整体读入), -1 为使用缺省分块大小 4KB 。
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：小文件读取模式下，会从文件当前指针位置开始读取，计算后文档指针在末尾；大文件读取模式下，会将文件指针移到开头从头读取，计算后文档指针在开头。

## 计算小型文件 MD5 哈希（基于 io.Reader 文件对象）
- `func MD5File(file io.Reader, key string) (string, error)`
 - `file` io.Reader 文件对象
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：小文件读取模式下，会从文件当前指针位置开始读取，计算后文档指针在末尾

## 计算大型文件 MD5 哈希（基于 *os.File 文件对象）
- `func MD5FileBig(file *os.File, key string, chunk float64) (string, error)`
 - `file` *os.File 文件对象
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - `chunk` float64 分块读取的每块数据量(B)。其中 0 为不分块(整体读入), -1 为使用缺省分块大小 4KB 。
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：大文件读取模式下(chunk!=0)，会将文件指针移到开头从头读取，计算后文档指针在开头。

## 计算 SHA1 字符串哈希
- `func SHA1String(data string, key string) string`
 - `data` string 要进行哈希的源字符串
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - return string 哈希之后的字符串。如果失败则返回空字符串。
 - 示例: SHA1String("Hello, World!") -> (40) 0a0a9f2a6772942557ab5355d76af442f8f65e01

## 计算文件 SHA1 哈希（基于文件路径）
- `func SHA1FilePath(filePath string, key string, chunk float64) (string, error)`
 - `filePath` string 要进行哈希文件路径
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - `chunk` float64 分块读取的每块数据量(B)。其中 0 为不分块(整体读入), -1 为使用缺省分块大小 4KB 。
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：小文件读取模式下，会从文件当前指针位置开始读取，计算后文档指针在末尾；大文件读取模式下，会将文件指针移到开头从头读取，计算后文档指针在开头。

## 计算小型文件 SHA1 哈希（基于 io.Reader 文件对象）
- `func SHA1File(file io.Reader, key string) (string, error)`
 - `file` io.Reader 文件对象
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：小文件读取模式下，会从文件当前指针位置开始读取，计算后文档指针在末尾

## 计算大型文件 SHA1 哈希（基于 *os.File 文件对象）
- `func SHA1FileBig(file *os.File, key string, chunk float64) (string, error)`
 - `file` *os.File 文件对象
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - `chunk` float64 分块读取的每块数据量(B)。其中 0 为不分块(整体读入), -1 为使用缺省分块大小 4KB 。
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：大文件读取模式下(chunk!=0)，会将文件指针移到开头从头读取，计算后文档指针在开头。

## 计算 SHA256 字符串哈希
- `func SHA256String(data string, key string) string`
 - `data` string 要进行哈希的源字符串
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - return string 哈希之后的字符串。如果失败则返回空字符串。
 - 示例: SHA256String("Hello, World!") -> (64) dffd6021bb2bd5b0af676290809ec3a53191dd81c7f70a4b28688a362182986f

## 计算文件 SHA256 哈希（基于文件路径）
- `func SHA256FilePath(filePath string, key string, chunk float64) (string, error)`
 - `filePath` string 要进行哈希文件路径
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - `chunk` float64 分块读取的每块数据量(B)。其中 0 为不分块(整体读入), -1 为使用缺省分块大小 4KB 。
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：小文件读取模式下，会从文件当前指针位置开始读取，计算后文档指针在末尾；大文件读取模式下，会将文件指针移到开头从头读取，计算后文档指针在开头。

## 计算小型文件 SHA256 哈希（基于 io.Reader 文件对象）
- `func SHA256File(file io.Reader, key string) (string, error)`
 - `file` io.Reader 文件对象
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：小文件读取模式下，会从文件当前指针位置开始读取，计算后文档指针在末尾

## 计算大型文件 SHA256 哈希（基于 *os.File 文件对象）
- `func SHA256FileBig(file *os.File, key string, chunk float64) (string, error)`
 - `file` *os.File 文件对象
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - `chunk` float64 分块读取的每块数据量(B)。其中 0 为不分块(整体读入), -1 为使用缺省分块大小 4KB 。
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：大文件读取模式下(chunk!=0)，会将文件指针移到开头从头读取，计算后文档指针在开头。

## 计算 SHA512 字符串哈希
- `func SHA512String(data string, key string) string`
 - `data` string 要进行哈希的源字符串
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - return string 哈希之后的字符串。如果失败则返回空字符串。
 - 示例: SHA512String("Hello, World!") -> (128) 374d794a95cdcfd8b35993185fef9ba368f160d8daf432d08ba9f1ed1e5abe6cc69291e0fa2fe0006a52570ef18c19def4e617c33ce52ef0a6e5fbe318cb0387

## 计算文件 SHA512 哈希（基于文件路径）
- `func SHA512FilePath(filePath string, key string, chunk float64) (string, error)`
 - `data` string 要进行哈希的源字符串
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - `chunk` float64 分块读取的每块数据量(B)。其中 0 为不分块(整体读入), -1 为使用缺省分块大小 4KB 。
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：小文件读取模式下，会从文件当前指针位置开始读取，计算后文档指针在末尾；大文件读取模式下，会将文件指针移到开头从头读取，计算后文档指针在开头。

## 计算小型文件 SHA512 哈希（基于 io.Reader 文件对象）
- `func SHA512File(file io.Reader, key string) (string, error)`
 - `file` io.Reader 文件对象
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：小文件读取模式下，会从文件当前指针位置开始读取，计算后文档指针在末尾

## 计算大型文件 SHA512 哈希（基于 *os.File 文件对象）
- `func SHA512FileBig(file *os.File, key string, chunk float64) (string, error)`
 - `file` *os.File 文件对象
 - `key`  string 使用 HMAC 算法带 Key 运算，空字符串为不使用
 - `chunk` float64 分块读取的每块数据量(B)。其中 0 为不分块(整体读入), -1 为使用缺省分块大小 4KB 。
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：大文件读取模式下(chunk!=0)，会将文件指针移到开头从头读取，计算后文档指针在开头。

## 计算哈希编码
- `func hashEncode(mode int16, dataByte []byte, key string) (string, error)`
 - `mode` int16  哈希模式 1:SHA1, 5:MD5, 256:SHA256, 512:SHA512
 - `dataByte` []byte 要进行哈希的数据
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误

## 计算字符串哈希
- `func hashEncodeString(mode int16, data string, key string) string`
 - `mode` int16  哈希模式 1:SHA1, 5:MD5, 256:SHA256, 512:SHA512
 - `data` string 要进行哈希的源字符串
 - return string 哈希之后的字符串，如果失败则返回空字符串。

## 计算文件哈希（基于文件路径）
- `func hashEncodeFilePath(mode int16, filePath string, chunk float64, key string) (string, error)`
 - `mode` int16 哈希模式 1:SHA1, 5:MD5, 256:SHA256, 512:SHA512
 - `filePath` string 文件路径

## 计算文件哈希（基于文件对象）
- `func hashEncodeFile(mode int16, smallFile io.Reader, bigFile *os.File, chunk float64, key string) (string, error)`
 - `mode` int16 哈希模式 1:SHA1, 5:MD5, 256:SHA256, 512:SHA512
 - `smallFile` io.Reader 小型文件对象
 - `bigFile`   *os.File  大型文件对象
 - `chunk` float64 分块读取的每块数据量(B)。其中 0 为不分块(整体读入), -1 为使用缺省分块大小 4KB 。
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意: smallFile 和 bigFile 选择其一输入，另一个传 nil 。
 - 注意: 如果 chunk 为 0 , 必须使用 smallFile , 否则必须使用 bigFile 。
 - 注意：大文件读取模式下(chunk!=0)，会将文件指针移到开头从头读取，计算后文档指针在开头。

## 计算小型文件哈希（基于文件路径）
- `func hashEncodeSmallFilePath(mode int16, filePath string, key string) (string, error)`
 - `mode` int16 哈希模式 1:SHA1, 5:MD5, 256:SHA256, 512:SHA512
 - `filePath` string 文件路径
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误

## 计算小型文件哈希（基于文件对象）
- `func hashEncodeSmallFile(mode int16, file io.Reader, key string) (string, error)`
 - `mode` int16 哈希模式 1:SHA1, 5:MD5, 256:SHA256, 512:SHA512
 - `file` io.Reader 文件对象
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：小文件读取模式下，会从文件当前指针位置开始读取，计算后文档指针在末尾

## 计算大型文件哈希（基于文件路径）
- `func hashEncodeBigFilePath(mode int16, filePath string, chunk float64) (string, error)`
 - `mode` int16 哈希模式 1:SHA1, 5:MD5, 256:SHA256, 512:SHA512
 - `filePath` string 文件路径
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误

## 计算大型文件哈希（基于文件对象）
- `func hashEncodeBigFile(mode int16, file *os.File, chunk float64) (string, error)`
 - `mode` int16 哈希模式 1:SHA1, 5:MD5, 256:SHA256, 512:SHA512
 - `file` io.Reader 文件对象
 - return string 哈希之后的字符串，如果失败则返回空字符串
 - return error  可能发生的错误
 - 注意：大文件读取模式下，会将文件指针移到开头从头读取，计算后文档指针在开头。

## 指定哈希算法
- `func hashMode(mode int16) func() hash.Hash`
 - `mode` int16  哈希模式 1:SHA1, 5:MD5, 256:SHA256, 512:SHA512
 - return func() hash.Hash 哈希函数

