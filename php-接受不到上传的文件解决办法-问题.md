# 问题：
* PHP 无法上传文件 $_FILES为空
* HTML表单中已设置属性 enctype="multipart/form-data"，仍让不起作用

# 解决措施
* 1.step 修改php.ini
  ```
  max_file_uploads =128M
  post_max_size = 128M 
  file_uploads = on
  ```
* 2.step 重启apache
