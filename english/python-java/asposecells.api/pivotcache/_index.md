---
title: "PivotCache Class"
linktitle: "PivotCache"
articleTitle: "PivotCache"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotCache class. Represents the memory cache for some PivotTable reports."
type: docs
weight: 4970
url: "/python-java/asposecells.api/pivotcache/"
keywords: "PivotCache, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotCache class

Represents the memory cache for some [PivotTable](../pivottable/) reports.

```python
class PivotCache
```

## Constructors

| Name | Description |
| --- | --- |
| [PivotCache](#constructor)() | Initializes a new instance of the PivotCache class. |

## Methods

| Name | Description |
| --- | --- |
| [dispose](#dispose)() | Release all resource. |
| [getMissingItemsLimit](#getmissingitemslimit)() | Gets the number of unused items to allow before discarding unused items. This value MUST be greater than -2 and less than 1048577. PivotCacheMissingItemsLimitConst; |
| [getPivotTables](#getpivottables)() | Gets all pivot tables with this pivot cache. |
| [getSourceType](#getsourcetype)() | Gets the PivotTableSourceType. See PivotTableSourceType |
| [refresh](#refresh)(PivotTableRefreshOption) | Refreshes data from the data source and calculates data for the view of all pivottables which data source is this pivot cache. |
| [refresh](#refresh_1)() | Refreshes data from the data source and calculates data for the view of all pivottables which data source is this pivot cache. |
| [setMissingItemsLimit](#setmissingitemslimit)(int) | Sets the number of unused items to allow before discarding unused items. This value MUST be greater than -2 and less than 1048577. PivotCacheMissingItemsLimitConst; |

### PivotCache() {#constructor}

Initializes a new instance of the PivotCache class.

### dispose() {#dispose}

Release all resource.

```python
def dispose(self) -> None
```

**Returns:** None

### getMissingItemsLimit() {#getmissingitemslimit}

Gets the number of unused items to allow before discarding unused items. This value MUST be greater than -2 and less than 1048577. PivotCacheMissingItemsLimitConst;

```python
def getMissingItemsLimit(self) -> int
```

**Returns:** int

### getPivotTables() {#getpivottables}

Gets all pivot tables with this pivot cache.

```python
def getPivotTables(self) -> list[PivotTable]
```

**Returns:** list[PivotTable]

### getSourceType() {#getsourcetype}

Gets the PivotTableSourceType. See PivotTableSourceType

```python
def getSourceType(self) -> int
```

**Returns:** int

### refresh(PivotTableRefreshOption) {#refresh}

Refreshes data from the data source and calculates data for the view of all pivottables which data source is this pivot cache.

```python
def refresh(self, option : PivotTableRefreshOption) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| option | PivotTableRefreshOption | The options for refreshing data source of pivot table. |

**Returns:** int

### refresh() {#refresh_1}

Refreshes data from the data source and calculates data for the view of all pivottables which data source is this pivot cache.

```python
def refresh(self) -> int
```

**Returns:** int

### setMissingItemsLimit(int) {#setmissingitemslimit}

Sets the number of unused items to allow before discarding unused items. This value MUST be greater than -2 and less than 1048577. PivotCacheMissingItemsLimitConst;

```python
def setMissingItemsLimit(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

