---
title: "IExportObjectListener Class"
linktitle: "IExportObjectListener"
articleTitle: "IExportObjectListener"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.IExportObjectListener class. Allows users to manipulate objects while exporting. The following example creates a Workbook, opens a file named..."
type: docs
weight: 3330
url: "/python-java/asposecells.api/iexportobjectlistener/"
keywords: "IExportObjectListener, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## IExportObjectListener class

Allows users to manipulate objects while exporting. The following example creates a [Workbook](../workbook/), opens a file named designer.xls in it and makes the horizontal and vertical scroll bars invisible for the [Workbook](../workbook/). It then replaces two string values with an Integer value and string value respectively within the spreadsheet and finally sends the updated file to the client browser.

```python
class IExportObjectListener
```

## Methods

| Name | Description |
| --- | --- |
| [exportObject](#exportobject)(ExportObjectEvent) | Export one object. |

### exportObject(ExportObjectEvent) {#exportobject}

Export one object.

```python
def exportObject(self, e : ExportObjectEvent) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| e | ExportObjectEvent | The event triggered when one object needs to be exported. |

**Returns:** The information about the result of exporting object.  For exporting objects when export workbook to HTML format, the result is URL string to access the saved Image from the html file which contains this exported object.  

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

