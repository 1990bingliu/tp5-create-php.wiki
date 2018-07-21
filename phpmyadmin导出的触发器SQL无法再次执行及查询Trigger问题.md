# SQL创建触发器问题解决办法
  * phpmyadmin 的SQL语句执行界面下的输入框中，修改语句界定符(`Delimiter`)修改为 `//` 或 `$$` 后再执行
  * 在命令提示符号中，或在代码中，则需要在执行创建触发器的SQL语句前修改 `Delimiter` 并在结束SQL语句时恢复 `Delimiter`，代码如下：
  ```
Delimiter $
CREATE TRIGGER deleteref BEFORE DELETE ON a
FOR EACH ROW begin
update b set registerStatus =0 WHERE OLD.id = id;
update  b set registerIP=NULL where OLD.id = id;
end$
Delimiter ;
  ```
# Trigger 触发器查询问题
  * 查看数据库中的所有表的触发器 `show Triggers`
  * 查看指定表的触发器 `show Triggers where 'Table' = 'table_name' ` (注意，当前字段字与关键字一样时，一定要加引号，如这里的Table本身是关键字，但里是指某个字段的意思)