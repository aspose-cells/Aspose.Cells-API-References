---
title: "WorkbookMetadata Class"
linktitle: "WorkbookMetadata"
articleTitle: "WorkbookMetadata"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.WorkbookMetadata class. Represents the meta data. The following example creates a WorkbookMetadata."
type: docs
weight: 8230
url: "/python-java/asposecells.api/workbookmetadata/"
keywords: "WorkbookMetadata, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## WorkbookMetadata class

Represents the meta data. The following example creates a WorkbookMetadata.

```python
class WorkbookMetadata
```

## Constructors

| Name | Description |
| --- | --- |
| [WorkbookMetadata](#constructor)(str, MetadataOptions) | Initializes a new instance of the WorkbookMetadata class. |

## Methods

| Name | Description |
| --- | --- |
| [getBuiltInDocumentProperties](#getbuiltindocumentproperties)() | Returns a DocumentProperty collection that represents all the built-in document properties of the spreadsheet. |
| [getCustomDocumentProperties](#getcustomdocumentproperties)() | Returns a DocumentProperty collection that represents all the custom document properties of the spreadsheet. |
| [getOptions](#getoptions)() | Gets the options of the metadata. |
| [save](#save)(str) | Save the modified metadata to the file. |

### WorkbookMetadata(str, MetadataOptions) {#constructor}

Initializes a new instance of the WorkbookMetadata class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |
| metadataOptions | MetadataOptions |  |

### getBuiltInDocumentProperties() {#getbuiltindocumentproperties}

Returns a DocumentProperty collection that represents all the  built-in document properties of the spreadsheet.

```python
def getBuiltInDocumentProperties(self) -> BuiltInDocumentPropertyCollection
```

**Returns:** [BuiltInDocumentPropertyCollection](../../../asposecells.api/builtindocumentpropertycollection/)

### getCustomDocumentProperties() {#getcustomdocumentproperties}

Returns a DocumentProperty collection that represents all the custom document properties of the spreadsheet.

```python
def getCustomDocumentProperties(self) -> CustomDocumentPropertyCollection
```

**Returns:** [CustomDocumentPropertyCollection](../../../asposecells.api/customdocumentpropertycollection/)

### getOptions() {#getoptions}

Gets the options of the metadata.

```python
def getOptions(self) -> MetadataOptions
```

**Returns:** [MetadataOptions](../../../asposecells.api/metadataoptions/)

### save(str) {#save}

Save the modified metadata to the file.

```python
def save(self, fileName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | str | The file name. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

