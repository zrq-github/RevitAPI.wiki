# ViewSchedule

作者：张荣庆

关键词：ViewShcedule



**ViewSchedule**：Revit中的明细表对象

**ScheduleField**：明细表中的字段属性

**ScheduleDefinition**：明细表中主要的信息都封装在这个类中



## Schedule Parameters and Shared Parameter GUID

明细表和共享参数的关系：

[The Building Coder: Schedule Parameters and Shared Parameter GUID (typepad.com)](https://thebuildingcoder.typepad.com/blog/2017/01/schedule-parameter-and-shared-parameter-guid.html)

- Field.ParameterId < -1 : BuiltInParameter – Field.ParameterId == BuiltInParameter value
- Field.ParameterId > 0 : SharedParameter
- Field.ParameterId = -1 : miscellaneous (calculated value, percentage)



**Shared Parameter:**

```c#
  SharedParameterElement shElem = doc.GetElement(
    Field.ParameterId) as SharedParameterElement;
```



**Built-in Parameter:**

You need an element (Elem) to get access to a BuiltInParameter, so you need to have a non-empty schedule.

```c#
  Parameter par = Elem.get_Parameter(
    (BuiltInParameter) Field.ParameterId.IntegerValue );
```



## 一些在开发上的问题

### 创建在部件中的明细表，部分参数无效

经过一些个人的测试，创建在部件中的明细表中的字段是无法捕获到部件的信息。推断是因为部件中的明细表是统计的部件中的信息，然而部件中是不可能还有部件的，所以明细表无法统计。

本来通过Revit的UI界面创建的明细表就拿不到部件实例的信息，就算是通过代码创建出来了能够添加部件字段的明细表也没有捕获到部件的数据。
