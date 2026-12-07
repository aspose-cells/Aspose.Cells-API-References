---
title: "PivotTableRefreshOption Class"
linktitle: "PivotTableRefreshOption"
articleTitle: "PivotTableRefreshOption"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotTableRefreshOption class. Represents the options of refreshing data source of the pivot table."
type: docs
weight: 5420
url: "/python-java/asposecells.api/pivottablerefreshoption/"
keywords: "PivotTableRefreshOption, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotTableRefreshOption class

Represents the options of refreshing data source of the pivot table.

```python
class PivotTableRefreshOption
```

## Constructors

| Name | Description |
| --- | --- |
| [PivotTableRefreshOption](#constructor)() | Initializes a new instance of the PivotTableRefreshOption class. |

## Methods

| Name | Description |
| --- | --- |
| [getKeepCachedLocalGroupData](#getkeepcachedlocalgroupdata)() | Indicates whether to keep cached local group data if the maximum and minimum values remain unchanged. The default value is false which means refreshing group with local setting. |
| [getReserveMissingPivotItemType](#getreservemissingpivotitemtype)() | Represents how to reserve missing pivot items. See ReserveMissingPivotItemType |
| [isKeepOriginalOrder](#iskeeporiginalorder)() | Indicates whether to keep pivot items' original order as old data source. |
| [setKeepCachedLocalGroupData](#setkeepcachedlocalgroupdata)(bool) | Indicates whether to keep cached local group data if the maximum and minimum values remain unchanged. The default value is false which means refreshing group with local setting. |
| [setKeepOriginalOrder](#setkeeporiginalorder)(bool) | Indicates whether to keep pivot items' original order as old data source. |
| [setReserveMissingPivotItemType](#setreservemissingpivotitemtype)(int) | Represents how to reserve missing pivot items. See ReserveMissingPivotItemType |

### PivotTableRefreshOption() {#constructor}

Initializes a new instance of the PivotTableRefreshOption class.

### getKeepCachedLocalGroupData() {#getkeepcachedlocalgroupdata}

Indicates whether to keep cached local group data if the maximum and minimum values remain unchanged. The default value is false which means refreshing group with local setting.

```python
def getKeepCachedLocalGroupData(self) -> bool
```

**Returns:** bool

### getReserveMissingPivotItemType() {#getreservemissingpivotitemtype}

Represents how to reserve missing pivot items. See ReserveMissingPivotItemType

```python
def getReserveMissingPivotItemType(self) -> int
```

**Returns:** int

### isKeepOriginalOrder() {#iskeeporiginalorder}

Indicates whether to keep pivot items' original order as old data source.

```python
def isKeepOriginalOrder(self) -> bool
```

**Returns:** bool

### setKeepCachedLocalGroupData(bool) {#setkeepcachedlocalgroupdata}

Indicates whether to keep cached local group data if the maximum and minimum values remain unchanged. The default value is false which means refreshing group with local setting.

```python
def setKeepCachedLocalGroupData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setKeepOriginalOrder(bool) {#setkeeporiginalorder}

Indicates whether to keep pivot items' original order as old data source.

```python
def setKeepOriginalOrder(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setReserveMissingPivotItemType(int) {#setreservemissingpivotitemtype}

Represents how to reserve missing pivot items. See ReserveMissingPivotItemType

```python
def setReserveMissingPivotItemType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

