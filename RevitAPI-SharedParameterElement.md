# SharedParameterElement

作者：张荣庆

关键词：SharedParameter 共享参数



**SharedParameterElement**：是共享参数元素



## 如何全局查找共享参数



```c#
 [Transaction( TransactionMode.ReadOnly )]
  public class CmdSharedParamGuids : IExternalCommand
  {
    public Result Execute(
      ExternalCommandData commandData,
      ref string message,
      ElementSet elements )
    {
      var uiapp = commandData.Application;
      var uidoc = uiapp.ActiveUIDocument;
      var doc = uidoc.Document;

      var bindingMap = doc.ParameterBindings;
      var it = bindingMap.ForwardIterator();
      it.Reset();

      while( it.MoveNext() )
      {
        var definition = (InternalDefinition) it.Key;

        var sharedParameterElement = doc.GetElement(
          definition.Id ) as SharedParameterElement;

        if( sharedParameterElement == null )
        {
          TaskDialog.Show( "non-shared parameter",
            definition.Name );
        }
        else
        {
          TaskDialog.Show( "shared parameter",
            $"{sharedParameterElement.GuidValue}"
              + "- {definition.Name}" );
        }
      }
      return Result.Succeeded;
    }
  }
```



