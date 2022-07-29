# Solid

[TOC]

## 简介

Solid是Revit的实体类

## RevitAPI提供

## SolidUtils

```C#
namespace Autodesk.Revit.DB
{
    //
    // Summary:
    //     Contains utility functions for solid operations.
    public static class SolidUtils
    {
        ......
    }
}
```

```C#
namespace Autodesk.Revit.DB
{
        //
    // Summary:
    //     A utility that allows construction of basic solid shapes.
    //
    // Remarks:
    //     The shapes created by these utilities are not a part of any Revit document, but
    //     can be used in conjunction with other geometric utilities from within API applications.
    public static class GeometryCreationUtilities
    {
    }
}
```

内置了一些方法

## 问题快速定位

- Solid如何进行偏移

  ```c#
  Autodesk.Revit.DB.SolidUtils.CreateTransformed(Solid solid, Transform transform);
  ```
