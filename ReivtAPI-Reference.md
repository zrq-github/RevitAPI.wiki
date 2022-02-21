# a Reference

作者：张荣庆

关键字：revit revitapi refernece

## 基本概念

它是对Revit中几何对象的稳定引用。在Revit中就是对该构件(element)或者基本几何（line,face）的指代。Reference应该是一个几何图元，改Reference通常应该会对应一个Element

## 标注

标注功能的情况比较多，主要是由于标注功能必须用到ReferenceArray，涉及：

1. Line的Reference
2. Face的Reference
3. FamilyInstance的Reference

**a.**在轴网标注功能中，获得轴网的Reference只需要对grid进行new Reference操作即可获得，即：var gridref = new Reference(grid).

**b.**Face的Reference操作主要用于对墙的标注，这里可能是大家用的最多的。要拿到Face首先要获取Solid，获取Solid就要拿到构件的GeometryElement，这里的描述是逆推，正常的套路如下：

1. new options()，对options的属性进行设置

2. 获取构件的GeometryElement

3. 通过GeometryElement获取GeometryInstance

4. 通过GeometryInstance拿到Solid

5. 通过Solid拿到FaceArray

6. 最后通过Face.Reference属性获取

如果不对options进行设置，得到的Reference就是null。

**c.** FamilyInstance的Reference这个是最神奇的，其函数有以下：

        //
        // Summary:
        //     Returns the Point Placement References for the Family Instance.
        //
        // Remarks:
        //     If a family instance has point placement references then they are returned by
        //     this method, otherwise an empty collection is returned. Examples of FamilyInstance
        //     objects that contain placement references are Panels and Flexible Components.
        public IList<FamilyPointPlacementReference> GetFamilyPointPlacementReferences();
        //
        // Summary:
        //     Returns the original geometry of the instance, before the instance is modified
        //     by joins, cuts, coping, extensions, or other post-processing.
        //
        // Parameters:
        //   options:
        //     The options used to obtain the geometry. Note that ComputeReferences may not
        //     be set to true.
        //
        // Exceptions:
        //   T:Autodesk.Revit.Exceptions.ArgumentException:
        //     Thrown when the options are not valid for this operation (ComputeReferences ==
        //     true)
        //
        // Remarks:
        //     This method returns the original geometry of the instance. The instance's geometry
        //     will reflect the values of all instance level parameters (e.g. reference levels
        //     for columns) and of the placement conditions (so a beam placed along a 20' long
        //     line will be 20' long). It excludes all modifications made to the geometry due
        //     to operations like joining, cutting, openings, coping, or extensions. The geometry
        //     will not include the GeometryInstance typically returned when you access the
        //     geometry of a FamilyInstance via Element.Geometry. But GeometryInstances may
        //     be encountered if there are nested family instances within the family. The geometry
        //     is returned in the coordinates of the FamilySymbol, not the coordinates of the
        //     instance. If needed, you can transform the returned GeometryElement using the
        //     GetTransformed() method, passing the results from GetTransform(), or some other
        //     user-defined transformation. The geometry returned is from Revit's internal computations
        //     and does not represent actual Revit geometry. Thus, you cannot use it as a reference
        //     for other geometry.
        public GeometryElement GetOriginalGeometry(Options options);
        //
        // Summary:
        //     Gets the family instance reference corresponding to the named reference plane
        //     in the instance's family.
        //
        // Parameters:
        //   name:
        //     The name of the reference plane in the family.
        //
        // Returns:
        //     Returns the family instance reference corresponding to the named reference plane
        //     in the instance's family. Returns null if there is no reference plane with this
        //     name in the family, or if the plane exists but its "Is Reference" property is
        //     "Not a Reference", or if the input string is empty.
        //
        // Exceptions:
        //   T:Autodesk.Revit.Exceptions.ArgumentNullException:
        //     A non-optional argument was null
        //
        // Remarks:
        //     If there is a reference plane in the instance's family that has the given name,
        //     and the plane's "Is Reference" property is not "Not a Reference", there will
        //     be a corresponding reference in the family's instance. This function returns
        //     that reference.
        public Reference GetReferenceByName(string name);
        //
        // Summary:
        //     Gets the name of the reference plane in the family corresponding to the given
        //     family instance reference.
        //
        // Parameters:
        //   reference:
        //     The family instance reference.
        //
        // Returns:
        //     Returns the name of the reference plane in the family corresponding to the given
        //     family instance reference. If the reference doesn't correspond to a named reference
        //     plane, returns an empty string.
        //
        // Exceptions:
        //   T:Autodesk.Revit.Exceptions.ArgumentNullException:
        //     A non-optional argument was null
        //
        // Remarks:
        //     If the given family reference corresponds to a named reference plane in the instance's
        //     family, the name of that reference plane will be returned. Otherwise, an empty
        //     string will be returned.
        public string GetReferenceName(Reference reference);
        //
        // Summary:
        //     Gets family instance references corresponding to the reference planes or reference
        //     lines of the given reference type in the instance's family.
        //
        // Parameters:
        //   referenceType:
        //     The family reference type.
        //
        // Returns:
        //     Returns all the family instance references corresponding to reference planes
        //     and reference lines of the given reference type.
        //
        // Exceptions:
        //   T:Autodesk.Revit.Exceptions.ArgumentOutOfRangeException:
        //     A value passed for an enumeration argument is not a member of that enumeration
        public IList<Reference> GetReferences(FamilyInstanceReferenceType referenceType);
        //
        // Summary:
        //     Gets the type of the reference plane or reference line in the instance's family
        //     corresponding to the given family instance reference.
        //
        // Parameters:
        //   reference:
        //     The family instance reference.
        //
        // Returns:
        //     Returns the type of the reference plane or reference line in the instance's family
        //     corresponding to the given family instance reference. Returns FamilyInstanceReferenceType.NotAReference
        //     if the instance reference doesn't correspond to a reference plane or line in
        //     the family.
        //
        // Exceptions:
        //   T:Autodesk.Revit.Exceptions.ArgumentNullException:
        //     A non-optional argument was null
        public FamilyInstanceReferenceType GetReferenceType(Reference reference);

当你在为FamilyInstance进行标注一直找不到Reference的时候，你可以试试这个，因为有的Reference并不是从Solid里去找，也不太像在Line里面找，这时候就要试试上面的函数了，举个最简单的用法：

familyinstance.GetReferences(FamilyInstanceReferenceType.CenterLeftRight).FirstOrDefault());

尽量不要通过GetReferenceByName的方式去找，name并不是区分Reference的标示，FamilyInstanceReferenceType是最保险的：

```C#
//
// Summary:
//     Corresponds to the possible values of parameter "Is Reference" of reference planes
//     and parameter "Reference" of reference lines in families. This enum is used to
//     identify references of family instances corresponding to reference planes and
//     reference lines in the family.
public enum FamilyInstanceReferenceType
{
    //
    // Summary:
    //     Reference plane whose "Is Reference" parameter is set to "Left". There may be
    //     no more than one such reference plane in the family. This reference is stable:
    //     if there is a dimension to this reference of an instance, and the instance's
    //     type or family is replaced, the dimension will survive.
    Left = 0,
    //
    // Summary:
    //     Reference plane whose "Is Reference" parameter is set to "Center (Left/Right)".
    //     There may be no more than one such reference plane in the family. This reference
    //     is stable: if there is a dimension to this reference of an instance, and the
    //     instance's type or family is replaced, the dimension will survive.
    CenterLeftRight = 1,
    //
    // Summary:
    //     Reference plane whose "Is Reference" parameter is set to "Right". There may be
    //     no more than one such reference plane in the family. This reference is stable:
    //     if there is a dimension to this reference of an instance, and the instance's
    //     type or family is replaced, the dimension will survive.
    Right = 2,
    //
    // Summary:
    //     Reference plane whose "Is Reference" parameter is set to "Front". There may be
    //     no more than one such reference plane in the family. This reference is stable:
    //     if there is a dimension to this reference of an instance, and the instance's
    //     type or family is replaced, the dimension will survive.
    Front = 3,
    //
    // Summary:
    //     Reference plane whose "Is Reference" parameter is set to "Center (Front/Back)".
    //     There may be no more than one such reference plane in the family. This reference
    //     is stable: if there is a dimension to this reference of an instance, and the
    //     instance's type or family is replaced, the dimension will survive.
    CenterFrontBack = 4,
    //
    // Summary:
    //     Reference plane whose "Is Reference" parameter is set to "Back". There may be
    //     no more than one such reference plane in the family. This reference is stable:
    //     if there is a dimension to this reference of an instance, and the instance's
    //     type or family is replaced, the dimension will survive.
    Back = 5,
    //
    // Summary:
    //     Reference plane whose "Is Reference" parameter is set to "Bottom". There may
    //     be no more than one such reference plane in the family. This reference is stable:
    //     if there is a dimension to this reference of an instance, and the instance's
    //     type or family is replaced, the dimension will survive.
    Bottom = 6,
    //
    // Summary:
    //     Reference plane whose "Is Reference" parameter is set to "Center (Elevation)".
    //     There may be no more than one such reference plane in the family. This reference
    //     is stable: if there is a dimension to this reference of an instance, and the
    //     instance's type or family is replaced, the dimension will survive.
    CenterElevation = 7,
    //
    // Summary:
    //     Reference plane whose "Is Reference" parameter is set to "Top". There may be
    //     no more than one such reference plane in the family. This reference is stable:
    //     if there is a dimension to this reference of an instance, and the instance's
    //     type or family is replaced, the dimension will survive.
    Top = 8,
    //
    // Summary:
    //     Reference plane whose "Is Reference" parameter is set to "Strong Reference",
    //     or reference line whose "Reference" parameter is set to "Strong Reference". There
    //     may be multiple such reference planes and lines in the family. These references
    //     are not stable: if there is a dimension to such reference, and the instance's
    //     family is replaced, the dimension is not guaranteed to survive.
    StrongReference = 9,
    //
    // Summary:
    //     Reference plane whose "Is Reference" parameter is set to "Weak Reference", or
    //     reference line whose "Reference" parameter is set to "Weak Reference". There
    //     may be multiple such reference planes and lines in the family. These references
    //     are not stable: if there is a dimension to such reference, and the instance's
    //     family is replaced, the dimension is not guaranteed to survive.
    WeakReference = 10,
    //
    // Summary:
    //     This value is returned from FamilyInstance::getReferenceType if the reference
    //     does not correspond to any reference plane or reference line in the family.
    NotAReference = 11
}
```

除了红框中的三个枚举，其它Type从FamilyInstance获取出来应该都是唯一的，大家可以试试。

## FamilyInstanceReferenceType

当我们调用函数的所给的参数的意义

```c#
public IList<Reference> GetReferences(FamilyInstanceReferenceType referenceType);
```

### 来源-族的参照平面

在编辑族的时候，我们一般都会有两个参照平面的线如下
![image-20220218095043733](images/image-参照线.png)

从上到下的参照平面线就是类型 **FamilyInstanceReferenceType.CenterLeftRight**
从左到右的参照平面先就是类型 **FamilyInstanceReferenceType.FamilyInstanceReferenceType**

当然也许也有其他的情况，但是这涉及到做族问题，在这里暂时不讨论。