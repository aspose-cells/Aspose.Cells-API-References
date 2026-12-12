---
title: "ValidationCollection Class"
linktitle: "ValidationCollection"
articleTitle: "ValidationCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ValidationCollection class. Represents data validation collection."
type: docs
weight: 7900
url: "/python-java/asposecells.api/validationcollection/"
keywords: "ValidationCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ValidationCollection class

Represents data validation collection.

```python
class ValidationCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)() | :deprecated: Use ValidationCollection.Add(CellArea) method instead. |
| [add](#add_1)(CellArea) | Adds a data validation to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the Validation element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getValidationInCell](#getvalidationincell)(int, int) | Gets the validation applied to given cell. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeACell](#removeacell)(int, int) | Removes all validation setting on the cell. |
| [removeArea](#removearea)(CellArea) | Removes all validation setting on the range.. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add() {#add}

:deprecated: Use ValidationCollection.Add(CellArea) method instead.

```python
def add(self) -> int
```

**Returns:** int

### add(CellArea) {#add_1}

Adds a data validation to the collection.

```python
def add(self, ca : CellArea) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | The area contains this validation. |

**Returns:** Validation object index.

### get(int) {#get}

Gets the Validation element at the specified index.

```python
def get(self, index : int) -> Validation
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### getValidationInCell(int, int) {#getvalidationincell}

Gets the validation applied to given cell.

```python
def getValidationInCell(self, row : int, column : int) -> Validation
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** Returns a Validation object or null if there is no validation for given cell

### removeACell(int, int) {#removeacell}

Removes all validation setting on the cell.

```python
def removeACell(self, row : int, column : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index of the cell. |
| column | int | The column index of the cell. |

**Returns:** None

### removeArea(CellArea) {#removearea}

Removes all validation setting on the range..

```python
def removeArea(self, ca : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | The range which contains the validations setting. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

