---
title: "TableStyleCollection Class"
linktitle: "TableStyleCollection"
articleTitle: "TableStyleCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TableStyleCollection class. Represents all custom table styles."
type: docs
weight: 7170
url: "/python-java/asposecells.api/tablestylecollection/"
keywords: "TableStyleCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TableStyleCollection class

Represents all custom table styles.

```python
class TableStyleCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addPivotTableStyle](#addpivottablestyle)(str) | Adds a custom pivot table style. |
| [addTableStyle](#addtablestyle)(str) | Adds a custom table style. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the table style by the index. |
| [get](#get_1)(str) | Gets the table style by the name. |
| [getBuiltinTableStyle](#getbuiltintablestyle)(int) | Gets the builtin table style |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getDefaultPivotStyleName](#getdefaultpivotstylename)() | Gets the default style name of pivot table . |
| [getDefaultTableStyleName](#getdefaulttablestylename)() | Gets the default style name of the table. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [setDefaultPivotStyleName](#setdefaultpivotstylename)(str) | Sets the default style name of pivot table . |
| [setDefaultTableStyleName](#setdefaulttablestylename)(str) | Sets the default style name of the table. |

### addPivotTableStyle(str) {#addpivottablestyle}

Adds a custom pivot table style.

```python
def addPivotTableStyle(self, name : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The pivot table style name. |

**Returns:** The index of the pivot table style.

### addTableStyle(str) {#addtablestyle}

Adds a custom table style.

```python
def addTableStyle(self, name : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The table style name. |

**Returns:** The index of the table style.

### get(int) {#get}

Gets the table style by the index.

```python
def get(self, index : int) -> TableStyle
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The position of the table style in the list. |

**Returns:** The table style object.

### get(str) {#get_1}

Gets the table style by the name.

```python
def get(self, name : str) -> TableStyle
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The table style name. |

**Returns:** The table style object.

### getBuiltinTableStyle(int) {#getbuiltintablestyle}

Gets the builtin table style

```python
def getBuiltinTableStyle(self, type : int) -> TableStyle
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | TableStyleType. The builtin table style type. |

**Returns:** [TableStyle](../../../asposecells.api/tablestyle/)

### getDefaultPivotStyleName() {#getdefaultpivotstylename}

Gets the  default style name of pivot table .

```python
def getDefaultPivotStyleName(self) -> str
```

**Returns:** str

### getDefaultTableStyleName() {#getdefaulttablestylename}

Gets the default style name of the table.

```python
def getDefaultTableStyleName(self) -> str
```

**Returns:** str

### setDefaultPivotStyleName(str) {#setdefaultpivotstylename}

Sets the  default style name of pivot table .

```python
def setDefaultPivotStyleName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setDefaultTableStyleName(str) {#setdefaulttablestylename}

Sets the default style name of the table.

```python
def setDefaultTableStyleName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

