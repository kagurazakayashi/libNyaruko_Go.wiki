# ./nyamysql/nyamysql.go
**MySQL 辅助查找器**

## 从SQL数据库中查找
- `func (p *NyaMySQL) QueryData(recn string, table string, where string, orderby string, limit string, Debug *log.Logger) (cmap.ConcurrentMap, error)`
 - 所有关键字除*以外需要用``包裹
 - `sqldb`   string      mysql数据库名，使用默认值只需填写""
 - `recn`    string      查找语句的返回。全部：*，指定：`id`
 - `table`   string      从哪个表中查找，此处可以使用关联语句
 - `where`   string      where语句部分，最前方不需要填写where，例：`id`=1
 - `orderby` string      排序，例：`id` ASC/DESC
 - `limit`   string      分页，例：1,10
 - `Debug`   *log.Logger 指定log对象，没有填写nil
 - return cmap.ConcurrentMap 和 error 对象，结构为：
 - {
 -     "0":{"id":1,"name":"1"},
 -     "1":{"id":2,"name":"2"}
 - }

## 向SQL数据库中添加
- `func (p *NyaMySQL) AddRecord(table string, key string, val string, values string, Debug *log.Logger) (int64, error)`
 - 所有关键字除*以外需要用``包裹
 - `sqldb`  string      mysql数据库名，使用默认值只需填写""
 - `table`  string      从哪个表中查找不需要``包裹
 - `key`    string      需要添加的列，需要以,分割
 - `val`    string      与key对应的值，以,分割
 - `values` string      (此项不为"",val无效)添加多行数据与key对应的值，以,分割,例(1,2),(2,3)
 - `Debug`  *log.Logger 指定log对象，没有填写nil
 - return int64 和 error 对象，返回添加行的id

## 从SQL数据库中修改指定的值
- `func (p *NyaMySQL) UpdataRecord(table string, updata string, where string, Debug *log.Logger) error`
 - 所有关键字除*以外需要用``包裹
 - `sqldb`  string mysql数据库名，使用默认值只需填写""
 - `table`  从哪个表中查找不需要``包裹
 - `updata` 需要修改的值，需要以,分割，例:`name`="aa",`age`=10
 - `where`  需要修改行的条件，例:`id`=10
 - `Debug`  *log.Logger 指定log对象，没有填写nil
 - return error

## 从SQL数据库中删除行
- `func (p *NyaMySQL) DeleteRecord(table string, key string, value string, and string, wherein string, Debug *log.Logger) error`
 - 所有关键字除*以外需要用``包裹
 - `sqldb`   string mysql数据库名，使用默认值只需填写""
 - `table`   string 从哪个表中查找不需要``包裹
 - `key`     string 根据哪个关键字删除
 - `value`   string 关键字对应的值
 - `and`     string 删除条件的附加条件会在语句末尾添加。可以写入 and 或 or 或其他逻辑关键字以添加多个判断条件
 - `wherein` string 以where xx in (wherein)的方式删除。wherein不为""时value无效，and 仍然有效
 - `Debug`   *log.Logger 指定log对象，没有填写nil
 - return    error

## 从SQL数据库中寻找
- `func (p *NyaMySQL) FreequeryData(sqlstr string, Debug *log.Logger) (cmap.ConcurrentMap, error)`
 - 所有关键字除*以外需要用``包裹
 - `sqldb`  string      MySQL 数据库名，使用默认值只需填写 ""
 - `sqlstr` string      需要运行的SQL语句
 - `Debug`  *log.Logger 指定log对象，没有填写nil
 - return   cmap.ConcurrentMap 和 error 对象，结构为：
 - {
 -     "0":{"id":1,"name":"1"},
 -     "1":{"id":2,"name":"2"}
 - }

