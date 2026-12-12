---
title: WorkbookSettings.IsDefaultEncrypted
second_title: Aspose.Cells for .NET API Reference
description: WorkbookSettings property. Indicates whether encrypting the workbook with default password if Structure and Windows of the workbook are locked
type: docs
url: /net/aspose.cells/workbooksettings/isdefaultencrypted/
---
## WorkbookSettings.IsDefaultEncrypted property

Indicates whether encrypting the workbook with default password if Structure and Windows of the workbook are locked.

```csharp
public bool IsDefaultEncrypted { get; set; }
```

### Remarks

The default value is false now. If Structure and Windows of the workbook are locked, Excel versions prior to 2013 apply file-level encryption by default; Excel 2013 and later do NOT encrypt the file.

### Examples

```csharp
using System;
using Aspose.Cells;

namespace AsposeCellsExamples
{
    public class WorkbookSettingsPropertyIsDefaultEncryptedDemo
    {
        public static void Run()
        {
            Workbook workbook = new Workbook(FileFormatType.Xlsx);
            Console.WriteLine("IsDefaultEncrypted: " + workbook.Settings.IsDefaultEncrypted);
            
            workbook.Settings.IsDefaultEncrypted = true;
            Console.WriteLine("After setting to true: " + workbook.Settings.IsDefaultEncrypted);
        }
    }
}
```

### See Also

* class [WorkbookSettings](../)
* namespace [Aspose.Cells](../../../aspose.cells/)
* assembly [Aspose.Cells](../../../)


