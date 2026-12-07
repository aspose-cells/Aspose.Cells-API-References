---
title: "CustomDocumentPropertyCollection Class"
linktitle: "CustomDocumentPropertyCollection"
articleTitle: "CustomDocumentPropertyCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CustomDocumentPropertyCollection class. A collection of custom document properties."
type: docs
weight: 1460
url: "/python-java/asposecells.api/customdocumentpropertycollection/"
keywords: "CustomDocumentPropertyCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CustomDocumentPropertyCollection class

A collection of custom document properties.

```python
class CustomDocumentPropertyCollection : DocumentPropertyCollection
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, str) | Creates a new custom document property of the PropertyType.String data type. |
| [add](#add_1)(str, int) | Creates a new custom document property of the PropertyType.Number data type. |
| [add](#add_2)(str, DateTime) | Creates a new custom document property of the PropertyType.DateTime data type. |
| [add](#add_3)(str, bool) | Creates a new custom document property of the PropertyType.Boolean data type. |
| [add](#add_4)(str, float) | Creates a new custom document property of the PropertyType.Float data type. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addLinkToContent](#addlinktocontent)(str, str) | Creates a new custom document property which links to content. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/documentpropertycollection/#contains)(str) | Returns true if a property with the specified name exists in the collection. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](../../asposecells.api/documentpropertycollection/#get)(str) | Returns a DocumentProperty object by the name of the property. |
| [get](../../asposecells.api/documentpropertycollection/#get)(int) | Returns a DocumentProperty object by index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/documentpropertycollection/#indexof)(str) | Gets the index of a property by name. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [remove](../../asposecells.api/documentpropertycollection/#remove)(str) | Removes a property with the specified name from the collection. |
| [removeAt](../../asposecells.api/documentpropertycollection/#removeat)(int) | Removes a property at the specified index. |
| [updateLinkedPropertyValue](#updatelinkedpropertyvalue)() | Updates values of all custom properties that are linked to content(use cell value of linked range to update value of custom property). |
| [updateLinkedRange](#updatelinkedrange)() | Updates all ranges that are linked to custom properties(use the value of custom document property to update cell value of linked range). |

### add(str, str) {#add}

Creates a new custom document property of the PropertyType.String data type.

```python
def add(self, name : str, value : str) -> DocumentProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the property. |
| value | str | The value of the property. |

**Returns:** The newly created property object.

### add(str, int) {#add_1}

Creates a new custom document property of the PropertyType.Number data type.

```python
def add(self, name : str, value : int) -> DocumentProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the property. |
| value | int | The value of the property. |

**Returns:** The newly created property object.

### add(str, DateTime) {#add_2}

Creates a new custom document property of the PropertyType.DateTime data type.

```python
def add(self, name : str, value : DateTime) -> DocumentProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the property. |
| value | DateTime | The value of the property. |

**Returns:** The newly created property object.

### add(str, bool) {#add_3}

Creates a new custom document property of the PropertyType.Boolean data type.

```python
def add(self, name : str, value : bool) -> DocumentProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the property. |
| value | bool | The value of the property. |

**Returns:** The newly created property object.

### add(str, float) {#add_4}

Creates a new custom document property of the PropertyType.Float data type.

```python
def add(self, name : str, value : float) -> DocumentProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the property. |
| value | float | The value of the property. |

**Returns:** The newly created property object.

### addLinkToContent(str, str) {#addlinktocontent}

Creates a new custom document property which links to content.

```python
def addLinkToContent(self, name : str, source : str) -> DocumentProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the property. |
| source | str | The source of the property. It should be the name of named range. |

**Returns:** The newly created property object.

### updateLinkedPropertyValue() {#updatelinkedpropertyvalue}

Updates values of all custom properties that are linked to content(use cell value of linked range to update value of custom property).

```python
def updateLinkedPropertyValue(self) -> None
```

**Returns:** None

### updateLinkedRange() {#updatelinkedrange}

Updates all ranges that are linked to custom properties(use the value of custom document property to update cell value of linked range).

```python
def updateLinkedRange(self) -> None
```

**Returns:** None

### See Also

* class [DocumentPropertyCollection](../documentpropertycollection/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

