# 问题描述
* tp5 无法使用Db::execute及 Db::query方法执行 带DELIMITER的语句
* 通过php无法创建 mysql 触发器 TRIGGER,无法执行 delimiter $ (修改mysql的语句界定符)语句
* sql代码如下
```
$sql='
DELIMITER $$
CREATE TRIGGER `delete_p` BEFORE DELETE ON `action_table` FOR EACH ROW BEGIN
DELETE FROM table_name2 WHERE id=old.id;
END
$$
DELIMITER ;
'

```
# 尝试措施
* 在tp5中，无论怎么操作，把delimiter删除后，再执行创建触发器SQL，或则，delimiter语句单独执行，都无法解决
* 用原生php，也无执行带delimiter的语句
# 解决措施
* 使用原生php，连接数据库，把delimiter语句删除后，再执行该SQL,完美解决代码如下：
```
mysqli_connect($dbconfig['hostname'],$dbconfig['username'],$dbconfig['password'],$dbconfig['database'])
    or die('Can not to connecting db!');
mysqli_query($db,"SET NAMES utf8");
$sql = '
CREATE TRIGGER `delete_p` BEFORE DELETE ON `action_table` FOR EACH ROW BEGIN
DELETE FROM table_name2 WHERE id=old.id;
END
mysqli_query($db,$sql); // 执行成功返回true
//mysqli_multi_query($db,$sql); //该语句也可执行
';
```
参考url: 
https://stackoverflow.com/questions/5311141/how-to-execute-mysql-command-delimiter