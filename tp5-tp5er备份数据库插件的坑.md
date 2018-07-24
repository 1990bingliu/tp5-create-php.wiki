1. 不支持mysql的触发器导入及导出
   `SHOW TRIGGERS WHERE `TABLE`= '{$table}' `，读取触发器
2. 不支持NULL值的导入及导出,从mysql读出NULL值会被转为''字符串
   措施:找到 `array_map("addslashes",$row)`，单独处理读取的每个值，判断NULL与非NULL情况
3. 不支持datatime格式为 0000-00-00 00:00:00的导入
```
SET SESSION sql_mode='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION';
````