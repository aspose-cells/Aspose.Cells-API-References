---
title: "CellsDataTableFactory Class"
linktitle: "CellsDataTableFactory"
articleTitle: "CellsDataTableFactory"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CellsDataTableFactory class. Utility to build ICellsDataTable from custom objects for user's convenience."
type: docs
weight: 650
url: "/python-java/asposecells.api/cellsdatatablefactory/"
keywords: "CellsDataTableFactory, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CellsDataTableFactory class

Utility to build [ICellsDataTable](../icellsdatatable/) from custom objects for user's convenience.

```python
class CellsDataTableFactory
```

## Methods

| Name | Description |
| --- | --- |
| [getInstance](#getinstance)(list[int], list[str]) | Creates ICellsDataTable from given sequence of integer values. |
| [getInstance](#getinstance_1)(list[int], bool) | Creates ICellsDataTable from given sequence of integer values. |
| [getInstance](#getinstance_2)(list[float], list[str]) | Creates ICellsDataTable from given sequence of double values. |
| [getInstance](#getinstance_3)(list[float], bool) | Creates ICellsDataTable from given sequence of double values. |
| [getInstance](#getinstance_4)(list[Any], list[str]) | Creates ICellsDataTable from given sequence of objects. |
| [getInstance](#getinstance_5)(list[list[Any]], bool, list[str]) | Creates an ICellsDataTable from a given sequence of objects. |
| [getInstance](#getinstance_6)(list[Any], bool) | Creates ICellsDataTable from given sequence of objects. |
| [getInstance](#getinstance_7)(list[list[int]]) | Creates ICellsDataTable from a given 2D array. |
| [getInstance](#getinstance_8)(list[list[float]]) | Creates ICellsDataTable from a given 2D array. |
| [getInstance](#getinstance_9)(list[list[Any]]) | Creates ICellsDataTable from a given 2D array. |
| [getInstance](#getinstance_10)(Collection) | Creates ICellsDataTable from given collection. |
| [getInstance](#getinstance_11)(Collection, bool) | Creates ICellsDataTable from given collection. |

### getInstance(list[int], list[str]) {#getinstance}

Creates ICellsDataTable from given sequence of integer values.

```python
def getInstance(self, vals : list[int], columnNames : list[str]) -> ICellsDataTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| vals | list[int] | int values to build table |
| columnNames | list[str] | Column names of the table. |

**Returns:** Instance of ICellsDataTable

### getInstance(list[int], bool) {#getinstance_1}

Creates ICellsDataTable from given sequence of integer values.

```python
def getInstance(self, vals : list[int], vertial : bool) -> ICellsDataTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| vals | list[int] | int values to build table |
| vertial | bool | whether build table by the int values vertiacally(true) or horizontally(false) |

**Returns:** Instance of ICellsDataTable

### getInstance(list[float], list[str]) {#getinstance_2}

Creates ICellsDataTable from given sequence of double values.

```python
def getInstance(self, vals : list[float], columnNames : list[str]) -> ICellsDataTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| vals | list[float] | double values to build table |
| columnNames | list[str] | Column names of the table. |

**Returns:** Instance of ICellsDataTable

### getInstance(list[float], bool) {#getinstance_3}

Creates ICellsDataTable from given sequence of double values.

```python
def getInstance(self, vals : list[float], vertial : bool) -> ICellsDataTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| vals | list[float] | double values to build table |
| vertial | bool | whether build table by the double values vertiacally(true) or horizontally(false) |

**Returns:** Instance of ICellsDataTable

### getInstance(list[Any], list[str]) {#getinstance_4}

Creates ICellsDataTable from given sequence of objects.

```python
def getInstance(self, vals : list[Any], columnNames : list[str]) -> ICellsDataTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| vals | list[Any] | objects to build table |
| columnNames | list[str] | Column names of the table. |

**Returns:** Instance of ICellsDataTable

### getInstance(list[list[Any]], bool, list[str]) {#getinstance_5}

Creates an ICellsDataTable from a given sequence of objects.

```python
def getInstance(self, vals : list[list[Any]], hasHeader : bool, columnNames : list[str]) -> ICellsDataTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| vals | list[list[Any]] | objects to build table |
| hasHeader | bool | Indicates whether the first row is header row. |
| columnNames | list[str] | Column names of the table. |

**Returns:** Instance of ICellsDataTable

### getInstance(list[Any], bool) {#getinstance_6}

Creates ICellsDataTable from given sequence of objects.

```python
def getInstance(self, vals : list[Any], vertial : bool) -> ICellsDataTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| vals | list[Any] | objects to build table |
| vertial | bool | whether build table by the objects vertiacally(true) or horizontally(false) |

**Returns:** Instance of ICellsDataTable

### getInstance(list[list[int]]) {#getinstance_7}

Creates ICellsDataTable from a given 2D array.

```python
def getInstance(self, vals : list[list[int]]) -> ICellsDataTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| vals | list[list[int]] | int values to build table |

**Returns:** Instance of ICellsDataTable

### getInstance(list[list[float]]) {#getinstance_8}

Creates ICellsDataTable from a given 2D array.

```python
def getInstance(self, vals : list[list[float]]) -> ICellsDataTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| vals | list[list[float]] | double values to build table |

**Returns:** Instance of ICellsDataTable

### getInstance(list[list[Any]]) {#getinstance_9}

Creates ICellsDataTable from a given 2D array.

```python
def getInstance(self, vals : list[list[Any]]) -> ICellsDataTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| vals | list[list[Any]] | objects to build table |

**Returns:** Instance of ICellsDataTable

### getInstance(Collection) {#getinstance_10}

Creates ICellsDataTable from given collection.

```python
def getInstance(self, collection : Collection) -> ICellsDataTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| collection | Collection | the collection to build table |

**Returns:** Instance of ICellsDataTable

### getInstance(Collection, bool) {#getinstance_11}

Creates ICellsDataTable from given collection.

```python
def getInstance(self, collection : Collection, hasHeader : bool) -> ICellsDataTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| collection | Collection | the collection to build table |
| hasHeader | bool | Indicates whether the first row is header |

**Returns:** Instance of ICellsDataTable

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

