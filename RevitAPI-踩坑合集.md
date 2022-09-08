# RevitAPI-踩坑

author: zrq

## 两直线求交点为null

在revt中,  使用API:

```c#
SetComparisonResult Intersect(Curve curve, out IntersectionResultArray resultArray);
```

有可能会造成有交点, 但是实际计算无交点的情况.

举例说明:

```c#
            XYZ xyz1 = new XYZ(169, 33, 0);
            XYZ xyz2 = new XYZ(274, 33, 0);
            Line line1 = Line.CreateBound(xyz1, xyz2);
            XYZ xyz3 = new XYZ(255, 0, 0);
            XYZ xyz4 = new XYZ(255, 50, 0);
            Line line2 = Line.CreateBound(xyz3, xyz4);
            XYZ InterPt1 = IntersectionPoint(line1, line2);

            Line line3 = Line.CreateBound(xyz3 - view.UpDirection * 1e+6, xyz3 + view.UpDirection * 1e+6);
            XYZ InterPt2 = IntersectionPoint(line1, line3);

            XYZ temyz1 = new XYZ(169, 33.304265565, 0);
            XYZ temxyz2 = new XYZ(274, 33.304265565, 0);
            Line temline1 = Line.CreateBound(temyz1, temxyz2);
            XYZ temxyz3 = new XYZ(250, 100000033.304265559, 0);
            XYZ temxyz4 = new XYZ(250, -99999966.695734441, 0);
            Line temline2 = Line.CreateBound(temxyz3, temxyz4);
            XYZ temInterPt1 = IntersectionPoint(temline1, temline2);
```

InterPt1:  有交点值

InterPt2:  有交点值

temInterPt1 : 无交点值

测试的结论:

1. 1e+6过大, 调整成1e+3可出结果.
2. 将 100000033.304265559  变成 100000033 也可以出结果

## 焦点不在几何视图上，功能运行错误

在最开始开发的时候，很多人都是使用的一下代码获取的视图

```c#
Autodesk.Revit.DB.View view = commandData.Application.ActiveUIDocument.ActiveView;
```

正入提示的一样，获取的当前激活的视图，由于revit内部的原因，项目浏览器也能被激活，也是ActiveView，就会造成这样的问题。

## 倾斜的管道, 不倾斜的隔热层

管道和隔热层都是线性构件. 如果管道是倾斜的, 隔热层肯定也是倾斜的. 但是直接从隔热层里面拿Line确实一根水平线, 匪夷所思.