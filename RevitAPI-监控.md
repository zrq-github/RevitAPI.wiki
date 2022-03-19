## 删除元素监控(变形)

### 使用 RevitCommandId

#### 使用的原因

​		正常使用监控 IUpdater , IUpdater 是事后功能, 如果是删除, 那么是元素已经被删除后, 才会触发. 并且通过ElementId拿不到Element, 所以添加到Element中的扩展数据就拿不到. 所以只能替换Revit的删除.



#### 代码用例

```c#
            UIApplication uiapp = new UIApplication(revitApp);
            RevitCommandId commandId = RevitCommandId.LookupPostableCommandId(PostableCommand.Delete);
            uiapp.RemoveAddInCommandBinding(commandId);
            try
            {
                AddInCommandBinding importBinding = uiapp.CreateAddInCommandBinding(commandId);
                importBinding.CanExecute += ImportBinding_CanExecute;
                importBinding.Executed += ImportBinding_Executed;
                importBinding.BeforeExecuted += ImportBinding_BeforeExecuted;
            }
            catch
            {
            }
```

说明: 

1. Executed 和 BeforeExecuted 只会生效一个
2. 如果绑定的 Executed, 删除的时候将调用 ImportBinding_Executed , 如果不在 ImportBinding_Executed 中删除,元素将不会删除.
3. 如果绑定的 BeforeExecuted, 选择的元素将会删除

#### 问题:

1. 在 BeforeExecuted 中 没事务不让删除,  有事务 抛操作异常错误.. 具体原因不知道

