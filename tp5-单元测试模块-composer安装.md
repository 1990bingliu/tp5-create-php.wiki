# 安装流程
1. 打开项目目录(vs code开发软件)，输入`$ composer require toptink/think-testing 1.*`
注意:
* tp5 v5.0.*的版本，只能安装think-testing的 v1.*的版本;tp5 v5.1.*方可安装最新的tink-testing的 v2.*版本
* 如php_openssl未启用，则`php.ini`中设置 `extension=php_openssl.dll`，重启apache
2. 漫长的等待后(30分钟左右),安装成功后，项目根目录中会多了一个`tests`目录及`phpunit.xml`，并包含两个文件 `TestCase.php`及`ExampleTest.php`
其中，`TestCase.php` 为开发者写测试用例类代码 需要继承的的父类,`ExampleTest.php` 为使用例子
3. 测试安装是否成功，输入 `$ php think unit`,测试通过，则如下：
```
D:\tp5_project> php think unit
PHPUnit 4.8.36 by Sebastian Bergmann and contributors.

..

Time: 359 ms, Memory: 6.30MB

OK (2 tests, 2 assertions)
```
测试失败，则如下:
```
D:\tp5_project>php think unit
PHPUnit 4.8.36 by Sebastian Bergmann and contributors.

F

Time: 311 ms, Memory: 7.12MB

There was 1 failure:

1) tests\ExampleTest::testBasicExample
Failed asserting that '<?xml version="1.0" encoding="utf-8"?><kungfu-robotics><state><code>200</code><msg>Kungfu Robot</msg></state><data></data></kungfu-robotics>' matches PCRE pattern "/ThinkPHP/i".

D:\tp5_project\vendor\phpunit\phpunit\src\Framework\Constraint.php:115
D:\tp5_project\vendor\phpunit\phpunit\src\Framework\Constraint.php:58
D:\tp5_project\vendor\phpunit\phpunit\src\Framework\Assert.php:2255
D:\tp5_project\vendor\phpunit\phpunit\src\Framework\Assert.php:1461
D:\tp5_project\vendor\topthink\think-testing\src\InteractsWithPages.php:69
D:\tp5_project\tests\ExampleTest.php:18
D:\tp5_project\vendor\phpunit\phpunit\src\Framework\TestCase.php:909
D:\tp5_project\vendor\phpunit\phpunit\src\Framework\TestCase.php:768
D:\tp5_project\vendor\phpunit\phpunit\src\Framework\TestResult.php:612
D:\tp5_project\vendor\phpunit\phpunit\src\Framework\TestCase.php:724
D:\tp5_project\vendor\phpunit\phpunit\src\Framework\TestSuite.php:722
D:\tp5_project\vendor\phpunit\phpunit\src\Framework\TestSuite.php:722
D:\tp5_project\vendor\phpunit\phpunit\src\TextUI\TestRunner.php:440
D:\tp5_project\php think unit\phpunit\src\TextUI\Command.php:149
D:\tp5_project\vendor\topthink\think-testing\src\command\Test.php:42
D:\tp5_project\thinkphp\library\think\console\Command.php:175
D:\tp5_project\thinkphp\library\think\Console.php:655
D:\tp5_project\thinkphp\library\think\Console.php:223
D:\tp5_project\thinkphp\library\think\Console.php:166
D:\tp5_project\thinkphp\library\think\Console.php:126
D:\tp5_project\thinkphp\console.php:20

FAILURES!
Tests: 1, Assertions: 2, Failures: 1.
```

4. 常用的断言
* assertTrue 为判断是否真
* assertFalse 为判断是否假
* assertGreaterThan为判断是否大于
* assertLessThanOrEqual判断是否小于或等于
* assertEquals为判断是否相等

* tp5单元测试使用帮助文档http://www.kancloud.cn/manual/thinkphp5/182511