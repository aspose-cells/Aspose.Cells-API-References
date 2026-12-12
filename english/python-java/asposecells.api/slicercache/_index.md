---
title: "SlicerCache Class"
linktitle: "SlicerCache"
articleTitle: "SlicerCache"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SlicerCache class. Represent summary description of slicer cache"
type: docs
weight: 6670
url: "/python-java/asposecells.api/slicercache/"
keywords: "SlicerCache, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SlicerCache class

Represent summary description of slicer cache

```python
class SlicerCache
```

## Methods

| Name | Description |
| --- | --- |
| [getCrossFilterType](#getcrossfiltertype)() | :deprecated: Use Slicer.ShowTypeOfItemsWithNoData property instead. |
| [getList](#getlist)() | Indicates whether the slicer associated with the specified slicer cache is based on an Non-OLAP data source. |
| [getName](#getname)() | Returns the name of the slicer cache. |
| [getSlicerCacheItems](#getslicercacheitems)() | Returns a SlicerCacheItem collection that contains the collection of all items in the slicer cache. Read-only |
| [getSourceName](#getsourcename)() | Returns the name of this slicer cache. |
| [setCrossFilterType](#setcrossfiltertype)(int) | :deprecated: Use Slicer.ShowTypeOfItemsWithNoData property instead. |

### getCrossFilterType() {#getcrossfiltertype}

:deprecated: Use Slicer.ShowTypeOfItemsWithNoData property instead.

```python
def getCrossFilterType(self) -> int
```

**Returns:** int

### getList() {#getlist}

Indicates whether the slicer associated with the specified slicer cache is based on an Non-OLAP data source.

```python
def getList(self) -> bool
```

**Returns:** bool

### getName() {#getname}

Returns the name of the slicer cache.

```python
def getName(self) -> str
```

**Returns:** str

### getSlicerCacheItems() {#getslicercacheitems}

Returns a SlicerCacheItem collection that contains the collection of all items in the slicer cache. Read-only

```python
def getSlicerCacheItems(self) -> SlicerCacheItemCollection
```

**Returns:** [SlicerCacheItemCollection](../../../asposecells.api/slicercacheitemcollection/)

### getSourceName() {#getsourcename}

Returns the name of this slicer cache.

```python
def getSourceName(self) -> str
```

**Returns:** str

### setCrossFilterType(int) {#setcrossfiltertype}

:deprecated: Use Slicer.ShowTypeOfItemsWithNoData property instead.

```python
def setCrossFilterType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

