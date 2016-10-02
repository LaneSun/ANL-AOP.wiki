**var theFunction = new anl.AOP.Ofunction**  
Ofunction用于创建包含一个参数的带事件函数**(建议使用一个对象来传入多个数据)**

## 属性:

### code
**function:** Ofunction所执行的目标代码,可作为方法使用
### onStart
**Array:** 执行目标代码前执行的代码组,可以用push向其中添加function,Efunction或Ofunction对象
### onStop
**Array:** 执行目标代码后执行的代码组,可以用push向其中添加function,Efunction或Ofunction对象

## 方法:

### run(object)
**1参数** 用于执行Ofunction