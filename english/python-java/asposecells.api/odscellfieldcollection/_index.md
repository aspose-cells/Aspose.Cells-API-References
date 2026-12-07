---
title: "OdsCellFieldCollection Class"
linktitle: "OdsCellFieldCollection"
articleTitle: "OdsCellFieldCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.OdsCellFieldCollection class. Represents the fields of ODS."
type: docs
weight: 4420
url: "/python-java/asposecells.api/odscellfieldcollection/"
keywords: "OdsCellFieldCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## OdsCellFieldCollection class

Represents the fields of ODS.

```python
class OdsCellFieldCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int, int, str) | Adds a field. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the field by the index. |
| [get](#get_1)(int, int) | Gets the field by row and column index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [updateFieldsValue](#updatefieldsvalue)() | Update fields value to the cells. |

### add(int, int, int, str) {#add}

Adds a field.

```python
def add(self, row : int, column : int, fieldType : int, format : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| column | int | The column index. |
| fieldType | int | OdsCellFieldType. The type of the field. |
| format | str | The number format of the field. |

**Returns:** int

### get(int) {#get}

Gets the field by the index.

```python
def get(self, index : int) -> OdsCellField
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** [OdsCellField](../../../asposecells.api/odscellfield/)

### get(int, int) {#get_1}

Gets the field by row and column index.

```python
def get(self, row : int, column : int) -> OdsCellField
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** [OdsCellField](../../../asposecells.api/odscellfield/)

### updateFieldsValue() {#updatefieldsvalue}

Update fields value to the cells.

```python
def updateFieldsValue(self) -> None
```

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

