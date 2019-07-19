### 使用Db类自动控制事务

Db::transaction(function(){ //相关事务处理});
```
  public function delete(){
        //第二条写的有问题，两条删除都不执行
        Db::transaction(function(){
            Db::table('user')->delete(111);                    
            Db::table('user')->delete(-1);
        });
    }
```

## 使用Db类手动控制事务
Db::transaction();
```
    public function delete(){
        // 启动事务
        Db::startTrans();
        try{
            $r=Db::table('user')->delete(110);
            if(!$r){
                throw new \Exception('删除失败');
            }else{
                throw new \Exception('删除成功');
            }
            // 提交事务
            Db::commit();
        } catch (\Exception $e) {
             dump($e->getMessage());
            // 回滚事务
            Db::rollback();
            //注意：回滚处理后，id为110的数据还在
        }
    }
```

## Model模型的事务处理

模型常用以下三个方法完成事务操作
```
$model->startTrans();   // 开启事务
$model->rollback();     // 事务回滚
$model->commit();       // 提交事务
```
只要一个模型开启了事务，别的模型都可使用rollback(),commit()方法完成事务操作

```
public function transaction()
{
    $modelA = model('A');
    $modelA->startTrans(); 　　　　        // 开启事务A
    $result = $modelA->save($data1);
    if($result === false){
        $modelA->rollBack();　　　　　　　　// 事务A回滚
        $this->error('添加A信息失败，请重试');
    }
  
    $modelB = model('B');
    $modelB->startTrans(); 　　　　        // 开启事务B
    $result = $modelB->save($data2);
    if($result === false){
        $modelB->rollBack();　　　　　　　　// 事务B回滚
        $modelA->rollBack();　　　　　　　　// 事务A回滚
        $this->error('添加B信息失败，请重试');
    }
  
    $modelC = model('C');
    $modelC->startTrans(); 　　　　        // 开启事务C
    $result = $modelC->save($data3);
    if($result === false){
        $modelC->rollBack();　　　　　　　　// 事务C回滚
        $modelB->rollBack();　　　　　　　　// 事务B回滚
        $modelA->rollBack();　　　　　　　　// 事务A回滚
        $this->error('添加C信息失败，请重试');
    }
  
    // 提交事务
    $modelC->commit();
    $modelB->commit();
    $modelA->commit();
  
    $this->success('添加成功', url('admin/index/add'));
}
``