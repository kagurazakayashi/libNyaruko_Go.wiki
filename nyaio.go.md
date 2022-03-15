# ./nyaio/nyaio.go
**文件读写**

## FileReadLine 的代理方法
- `func SetNyaReadFileLineHandler(handler NyaReadFileLineHandler)`
 - `lineText` string 当前行的文本内容
 - `lineNum`  uint   当前行号
 - `isEnd`    bool   本条是否为文件的末尾
 - return     error  可能遇到的错误

## 读取文本文件
- `func FileRead(filePath string) (string, error)`
 - `filePath` string 文件路径
 - return     string 读取到的内容
 - return     error  可能遇到的错误

## 逐行读取文本文件（适用于大量行大文件）
- `func FileReadLine(filePath string) error`
 - 需要实现 NyaReadFileLineHandler 代理方法接收
 - `filePath` string 文件路径
 - return     error  可能遇到的错误

## 文件或文件夹是否存在
- `func FileExist(filePath string) (int8, error)`
 - `filePath` string 文件路径
 - return     int8   判断结果( >0 即存在):
 - -1 发生错误
 -  0 不存在
 -  1 存在，是文件
 -  2 存在，是文件夹
 -  3 存在，不知道是文件还是文件夹
 - return     error  可能遇到的错误

## 获取文件信息
- `func FileInfo(filePath string) (NyaFileInfo, error)`
 - `filePath` string      文件路径
 - return     NyaFileInfo 文件信息
 - return     error       可能遇到的错误

## 拷贝文件
- `func FileCopy(srcPath string, dstPath string, options ...OptionConfig) (written int64, err error)`
 - `srcPath` string 源文件案路径
 - `dstPath` string 目标文件路径
-   `options` ...OptionConfig 可选配置，运行 `Option_*` 函数输入
  - `permission` uint32 新建文件的权限，缺省 644
 - return    int64  写入的数据量
 - return    error  可能遇到的错误

## 新建文件夹
- `func FolderCreate(dirPath string, options ...OptionConfig) (bool, error)`
 - `dirPath` string 新建文档夹路径
-   `options` ...OptionConfig 可选配置，运行 `Option_*` 函数输入
  - `permission` uint32 新建文件夹的权限，缺省 755
 - return    bool   是否实际创建（若为 false 且无 error ，则文档夹已经存在）
 - return    error  可能遇到的错误

## 获取指定文件夹下的所有文件
- `func FileList(dirPth string, recursive bool, suffix string) ([]string, error)`
 - `dirPth`    string 要搜索的文件夹路径
 - `recursive` bool   是否需要遍历子文件夹
 - `suffix`    string 关键词，只列出包含指定关键词的文件名（英文不区分大小写）

## 获取指定目录下的所有文件夹
- `func ListDir(dirPth string) ([]string, error)`

## 获取当前程序所在文件夹路径
- `func GetCurrentPath() string`
 - return string 当前程序所在文件夹路径

