Ezsql目前已完全集成到Phprs中，是一个简单易用的数据库操作类，可操作的数据库包括但不限于Mysql、MsSql。

# 如何使用：

`$db = new \PDO($dsn, $username, $passwd);`

## 查询记录SELECT
```
$res = Sql::select('a, b')
   ->from('table')
   ->leftJoin('table1')->on('table.id=table1.id')
   ->where('a=?',1)
   ->groupBy('b')->having('sum(b)=?', 2)
   ->orderBy('c', Sql::$ORDER_BY_ASC)
   ->limit(0,1)
   ->forUpdate()->of('d')
   ->get($db);
```
## 更新记录UPDATE
```
$rows = Sql::update('table')
   ->set('a', 1)
   ->where('b=?', 2)
   ->orderBy('c', Sql::$ORDER_BY_ASC)
   ->limit(1)
   ->exec($db)
   ->rows
```
## 插入数据INSERT
```
$newId = Sql::insertInto('table')
   ->values(['a'=>1])
   ->exec($db)
   ->lastInsertId()
```
## 删除数据DELETE
```
$rows = Sql::deleteFrom('table')
   ->where('b=?', 2)
   ->orderBy('c', Sql::$ORDER_BY_ASC)
   ->limit(1)
   ->exec($db)
   ->rows
```
