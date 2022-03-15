# ./nyacrypt/random.go
**随机信息生成器**

## 创建随机数
- `func RandomNumber(min int, max int) int`
 - `min`  int 最小值
 - `max`  int 最大值
 - return int 生成的随机数

## 创建随机字符串
- `func RandomString(length int, charDic string) string`
 - `length`  int    要生成的字符串长度
 - `charDic` string 要包含的字符串类型
 - 0:所有数字 a:所有小写字母 A:所有大写字母 @:符号
 - 例如: `0aA`: 包含所有数字、所有小写字母、所有大写字母
 - return    string 创建的随机字符串

