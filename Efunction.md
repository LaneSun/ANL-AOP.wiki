**var theFunction = new anl.AOP.Efunction**  
Efunction用于创建一个无参的带事件函数

## 属性:

### code
**function:** Efunction所执行的目标代码,可作为方法使用
### onStart
**Array:** 执行目标代码前执行的代码组,可以用push向其中添加function,Efunction或Ofunction对象
### onStop
**Array:** 执行目标代码后执行的代码组,可以用push向其中添加function,Efunction或Ofunction对象

## 方法:

### run()
**无参数** 用于执行Efunction