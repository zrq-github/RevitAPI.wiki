# Revit开发问题导航

## 视图相关问题

- **想获取当前激活视图, 却获取到的是浮动窗口?**
不要使用 ApplicationParams.UIApp.ActiveUIDocument.ActiveView
使用 ApplicationParams.UIApp.ActiveUIDocument.ActiveGraphicalView
因为对于Revit来说, 当你的焦点在其他面板的时候, 通过 ActiveView 获取到的不是激活的渲染视图.

- **显示分析样式不能及时刷新**
使用 UIApplication.ActiveUIDocument.RefreshActiveView(); 就可以不用事务就可以刷新了

## 未分类

- **BoundingBox获取的 Max Min 不准确**
具体可以看 Solid.GetBoundingBox() 的描述.
通过部分API拿到的 BoundingBOx 的 Transfrom 不一定是默认的.
所以需要拿到正确的最大最小点需要转换一下
