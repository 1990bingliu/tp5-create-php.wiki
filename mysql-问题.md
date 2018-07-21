# mysql phpmyadmin导出的触发器SQL无法再次执行问题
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