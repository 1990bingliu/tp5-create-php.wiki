# 现象：
代码没啥问题，数据库好像也没啥问题，但在使用tp5的模型输出数据时(`$youModel->toarray()`)，有时会提示出错
`A non well formed numeric value encountered`
# 解决措施
在 model中，增加如下方法
```
    //返回原有数据  不自动进行时间转换
    protected function getCreateTimeAttr($time)
    {
        return $time;
    }
```