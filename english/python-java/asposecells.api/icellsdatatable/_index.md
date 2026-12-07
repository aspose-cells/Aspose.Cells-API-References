---
title: "ICellsDataTable Class"
linktitle: "ICellsDataTable"
articleTitle: "ICellsDataTable"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ICellsDataTable class. Represents data table."
type: docs
weight: 3280
url: "/python-java/asposecells.api/icellsdatatable/"
keywords: "ICellsDataTable, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ICellsDataTable class

Represents data table.

```python
class ICellsDataTable
```

## Methods

| Name | Description |
| --- | --- |
| [beforeFirst](#beforefirst)() | Move the cursor to the front of this object, just before the first row. |
| [get](#get)(int) | Gets the data stored in the column specified by index. |
| [get](#get_1)(str) | Gets the data stored in the column specified by column name. |
| [getColumns](#getcolumns)() | Gets the columns' name. |
| [getCount](#getcount)() | Gets the count of the records. -1 for unknown records count. |
| [next](#next)() | Moves the cursor down one row from its current position. |

### beforeFirst() {#beforefirst}

Move the cursor to the front of this object, just before the first row.

```python
def beforeFirst(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the data stored in the column specified by index.

```python
def get(self, columnIndex : int) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | The zero-based index of the column. |

**Returns:** Any

### get(str) {#get_1}

Gets the data stored in the column specified by column name.

```python
def get(self, columnName : str) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnName | str | The column name. |

**Returns:** Any

### getColumns() {#getcolumns}

Gets the columns' name.

```python
def getColumns(self) -> list[str]
```

**Returns:** list[str]

### getCount() {#getcount}

Gets the count of the records. -1 for unknown records count.

```python
def getCount(self) -> int
```

**Returns:** int

### next() {#next}

Moves the cursor down one row from its current position.

```python
def next(self) -> bool
```

**Returns:** bool

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

