# Schema

作者：张荣庆

## 基本概念

**Schema** ：

在Revit里面的含义是数据扩展表 这个表的ID在Revit全局唯一

**SchemaBuilder**：

是写给 **Schema** 的属性，添加三种字段

```c#
public FieldBuilder AddArrayField(string fieldName, Type fieldType);
public FieldBuilder AddMapField(string fieldName, Type keyType, Type valueType);
public FieldBuilder AddSimpleField(string fieldName, Type fieldType);
```

一部分信息

```c#
public SchemaBuilder SetReadAccessLevel(AccessLevel readAccessLevel);
public SchemaBuilder SetSchemaName(string schemaName);
public SchemaBuilder SetVendorId(string vendorId);
public SchemaBuilder SetWriteAccessLevel(AccessLevel writeAccessLevel);
```



## 如何比较

在 revit 中，每个 Schema 都有一个唯一的ID。

如果 **ID相同** 但是 **SchemaBuilder** 内的信息不一致，就会被revit判断为不同的扩展数据结构。可能会造成数据消失。



## 坑

