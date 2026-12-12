---
title: "PivotTableCollection Class"
linktitle: "PivotTableCollection"
articleTitle: "PivotTableCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotTableCollection class. Represents the collection of all the PivotTable objects on the specified worksheet."
type: docs
weight: 5380
url: "/python-java/asposecells.api/pivottablecollection/"
keywords: "PivotTableCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotTableCollection class

Represents the collection of all the [PivotTable](../pivottable/) objects on the specified worksheet.

```python
class PivotTableCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, str) | Adds a new modern PivotTable (since Excel 2007) at the specified worksheet row and column position with default options. |
| [add](#add_1)(str, str, PivotTableCreateOptions) | Adds a new modern PivotTable (since Excel 2007) at the specified worksheet row and column position with default options. |
| [add](#add_2)(str, int, int) | Adds a new modern PivotTable (since Excel 2007) at the specified worksheet row and column position with default options. |
| [add](#add_3)(str, int, int, PivotTableCreateOptions) | Adds a new PivotTable at the specified worksheet row and column position. |
| [add](#add_4)(str, str, str) | :deprecated: Use PivotTableCollection.Add(string, int, int, PivotTableCreateOptions) overload instead. This method is equivalent to setting NewPivotTableOptions.IsXlsClassic = true. |
| [add](#add_5)(str, str, str, bool) | :deprecated: Use PivotTableCollection.Add(string, string, PivotTableCreateOptions) overload instead. This method is equivalent to setting NewPivotTableOptions.IsXlsClassic = true. |
| [add](#add_6)(str, int, int, str) | :deprecated: Use PivotTableCollection.Add(string, int, int, PivotTableCreateOptions) overload instead. This method is equivalent to setting NewPivotTableOptions.IsXlsClassic = true. |
| [add](#add_7)(str, int, int, str, bool) | :deprecated: Use PivotTableCollection.Add(string, int, int, PivotTableCreateOptions) overload instead. This method is equivalent to setting NewPivotTableOptions.IsXlsClassic = true. |
| [add](#add_8)(str, int, int, str, bool, bool) | :deprecated: Use PivotTableCollection.Add(string, int, int, PivotTableCreateOptions) overload instead. This method is equivalent to setting NewPivotTableOptions.IsXlsClassic = true. |
| [add](#add_9)(str, str, str, bool, bool) | :deprecated: Use PivotTableCollection.Add(string, int, int, PivotTableCreateOptions) overload instead. This method is equivalent to setting NewPivotTableOptions.IsXlsClassic = true. |
| [add](#add_10)(PivotTable, str, str) | Adds a new PivotTable based on another PivotTable. |
| [add](#add_11)(PivotTable, int, int, str) | Adds a new PivotTable based on another PivotTable. |
| [add](#add_12)(list[str], bool, PivotPageFields, str, str) | Adds a new PivotTable Object to the collection with multiple consolidation ranges as data source. |
| [add](#add_13)(list[str], bool, PivotPageFields, int, int, str) | Adds a new PivotTable Object to the collection with multiple consolidation ranges as data source. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](#clear)() | Clears all pivot tables. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [dispose](#dispose)() | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [get](#get)(int) | Gets the PivotTable report by index. |
| [get](#get_1)(str) | Gets the PivotTable report by pivottable's name. |
| [get](#get_2)(int, int) | Gets the PivotTable locates in the cell. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [remove](#remove)(PivotTable) | Deletes the specified PivotTable and delete the PivotTable data |
| [remove](#remove_1)(PivotTable, bool) | Deletes the specified PivotTable |
| [removeAt](#removeat)(int) | Deletes the PivotTable at the specified index and delete the PivotTable data |
| [removeAt](#removeat_1)(int, bool) | Deletes the PivotTable at the specified index |

### add(str, str) {#add}

Adds a new modern PivotTable (since Excel 2007) at the specified worksheet row and column position with default options.

```python
def add(self, sourceData : str, cellName : str) -> PivotTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceData | str | The data cell range for the new PivotTable. Example: Sheet1!A1:C8 |
| cellName | str | The name of the upper-left corner cell for the PivotTable destination. |

**Returns:** The newly created PivotTable instance.

### add(str, str, PivotTableCreateOptions) {#add_1}

Adds a new modern PivotTable (since Excel 2007) at the specified worksheet row and column position with default options.

```python
def add(self, sourceData : str, cellName : str, options : PivotTableCreateOptions) -> PivotTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceData | str | The data cell range for the new PivotTable. Example: Sheet1!A1:C8 |
| cellName | str | The name of the upper-left corner cell for the PivotTable destination. |
| options | PivotTableCreateOptions | The options of creating pivot table. |

**Returns:** The newly created PivotTable instance.

### add(str, int, int) {#add_2}

Adds a new modern PivotTable (since Excel 2007) at the specified worksheet row and column position with default options.

```python
def add(self, sourceData : str, row : int, column : int) -> PivotTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceData | str | The data cell range for the new PivotTable. Example: Sheet1!A1:C8 |
| row | int | The zero-based row index of the upper-left corner for the PivotTable destination. |
| column | int | The zero-based column index of the upper-left corner for the PivotTable destination. |

**Returns:** The newly created PivotTable instance.

### add(str, int, int, PivotTableCreateOptions) {#add_3}

Adds a new PivotTable at the specified worksheet row and column position.

```python
def add(self, sourceData : str, row : int, column : int, options : PivotTableCreateOptions) -> PivotTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceData | str | The data cell range for the new PivotTable. Example: Sheet1!A1:C8 |
| row | int | The zero-based row index of the upper-left corner for the PivotTable destination. |
| column | int | The zero-based column index of the upper-left corner for the PivotTable destination. |
| options | PivotTableCreateOptions | PivotTable creation options. |

**Returns:** The newly created PivotTable instance.

### add(str, str, str) {#add_4}

:deprecated: Use PivotTableCollection.Add(string, int, int, PivotTableCreateOptions) overload instead. This method is equivalent to setting NewPivotTableOptions.IsXlsClassic = true.

```python
def add(self, sourceData : str, destCellName : str, tableName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceData | str |  |
| destCellName | str |  |
| tableName | str |  |

**Returns:** int

### add(str, str, str, bool) {#add_5}

:deprecated: Use PivotTableCollection.Add(string, string, PivotTableCreateOptions) overload instead. This method is equivalent to setting NewPivotTableOptions.IsXlsClassic = true.

```python
def add(self, sourceData : str, destCellName : str, tableName : str, useSameSource : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceData | str |  |
| destCellName | str |  |
| tableName | str |  |
| useSameSource | bool |  |

**Returns:** int

### add(str, int, int, str) {#add_6}

:deprecated: Use PivotTableCollection.Add(string, int, int, PivotTableCreateOptions) overload instead. This method is equivalent to setting NewPivotTableOptions.IsXlsClassic = true.

```python
def add(self, sourceData : str, row : int, column : int, tableName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceData | str |  |
| row | int |  |
| column | int |  |
| tableName | str |  |

**Returns:** int

### add(str, int, int, str, bool) {#add_7}

:deprecated: Use PivotTableCollection.Add(string, int, int, PivotTableCreateOptions) overload instead. This method is equivalent to setting NewPivotTableOptions.IsXlsClassic = true.

```python
def add(self, sourceData : str, row : int, column : int, tableName : str, useSameSource : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceData | str |  |
| row | int |  |
| column | int |  |
| tableName | str |  |
| useSameSource | bool |  |

**Returns:** int

### add(str, int, int, str, bool, bool) {#add_8}

:deprecated: Use PivotTableCollection.Add(string, int, int, PivotTableCreateOptions) overload instead. This method is equivalent to setting NewPivotTableOptions.IsXlsClassic = true.

```python
def add(self, sourceData : str, row : int, column : int, tableName : str, useSameSource : bool, isXlsClassic : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceData | str |  |
| row | int |  |
| column | int |  |
| tableName | str |  |
| useSameSource | bool |  |
| isXlsClassic | bool |  |

**Returns:** int

### add(str, str, str, bool, bool) {#add_9}

:deprecated: Use PivotTableCollection.Add(string, int, int, PivotTableCreateOptions) overload instead. This method is equivalent to setting NewPivotTableOptions.IsXlsClassic = true.

```python
def add(self, sourceData : str, cell : str, tableName : str, useSameSource : bool, isXlsClassic : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceData | str |  |
| cell | str |  |
| tableName | str |  |
| useSameSource | bool |  |
| isXlsClassic | bool |  |

**Returns:** int

### add(PivotTable, str, str) {#add_10}

Adds a new PivotTable based on another PivotTable.

```python
def add(self, pivotTable : PivotTable, destCellName : str, tableName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivotTable | PivotTable | The source pivotTable. |
| destCellName | str | The cell in the upper-left corner of the PivotTable report's destination range. |
| tableName | str | The name of the new PivotTable report. |

**Returns:** The new added PivotTable index.

### add(PivotTable, int, int, str) {#add_11}

Adds a new PivotTable based on another PivotTable.

```python
def add(self, pivotTable : PivotTable, row : int, column : int, tableName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivotTable | PivotTable | The source pivotTable. |
| row | int | Row index of the cell in the upper-left corner of the PivotTable report's destination range. |
| column | int | Column index of the cell in the upper-left corner of the PivotTable report's destination range. |
| tableName | str | The name of the new PivotTable report. |

**Returns:** The new added PivotTable index.

### add(list[str], bool, PivotPageFields, str, str) {#add_12}

Adds a new PivotTable Object to the collection with multiple consolidation ranges as data source.

```python
def add(self, sourceData : list[str], isAutoPage : bool, pageFields : PivotPageFields, destCellName : str, tableName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceData | list[str] | The multiple consolidation ranges,such as {"Sheet1!A1:C8","Sheet2!A1:B8"} |
| isAutoPage | bool | Whether auto create a single page field. |
| pageFields | PivotPageFields | The pivot page field items. |
| destCellName | str | destCellName The name of the new PivotTable report. |
| tableName | str | the name of the new PivotTable report. |

**Returns:** The new added PivotTable index.

### add(list[str], bool, PivotPageFields, int, int, str) {#add_13}

Adds a new PivotTable Object to the collection with multiple consolidation ranges as data source.

```python
def add(self, sourceData : list[str], isAutoPage : bool, pageFields : PivotPageFields, row : int, column : int, tableName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceData | list[str] | The multiple consolidation ranges,such as {"Sheet1!A1:C8","Sheet2!A1:B8"} |
| isAutoPage | bool | Whether auto create a single page field. |
| pageFields | PivotPageFields | The pivot page field items. |
| row | int | Row index of the cell in the upper-left corner of the PivotTable report's destination range. |
| column | int | Column index of the cell in the upper-left corner of the PivotTable report's destination range. |
| tableName | str | The name of the new PivotTable report. |

**Returns:** The new added PivotTable index.

### clear() {#clear}

Clears all pivot tables.

```python
def clear(self) -> None
```

**Returns:** None

### dispose() {#dispose}

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

```python
def dispose(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the PivotTable report by index.

```python
def get(self, index : int) -> PivotTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [PivotTable](../../../asposecells.api/pivottable/)

### get(str) {#get_1}

Gets the PivotTable report by pivottable's name.

```python
def get(self, name : str) -> PivotTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str |  |

**Returns:** [PivotTable](../../../asposecells.api/pivottable/)

### get(int, int) {#get_2}

Gets the PivotTable locates in the cell.

```python
def get(self, row : int, column : int) -> PivotTable
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int |  |
| column | int |  |

**Returns:** [PivotTable](../../../asposecells.api/pivottable/)

### remove(PivotTable) {#remove}

Deletes the specified PivotTable and delete the PivotTable data

```python
def remove(self, pivotTable : PivotTable) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivotTable | PivotTable | PivotTable object |

**Returns:** None

### remove(PivotTable, bool) {#remove_1}

Deletes the specified PivotTable

```python
def remove(self, pivotTable : PivotTable, keepData : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivotTable | PivotTable | PivotTable object |
| keepData | bool | Whether to keep the PivotTable data |

**Returns:** None

### removeAt(int) {#removeat}

Deletes the PivotTable at the specified index and delete the PivotTable data

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | the position index in PivotTable collection |

**Returns:** None

### removeAt(int, bool) {#removeat_1}

Deletes the PivotTable at the specified index

```python
def removeAt(self, index : int, keepData : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | the position index in PivotTable collection |
| keepData | bool | Whether to keep the PivotTable data |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

