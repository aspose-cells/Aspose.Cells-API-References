---
title: "SubtotalSetting Class"
linktitle: "SubtotalSetting"
articleTitle: "SubtotalSetting"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SubtotalSetting class. Represents the setting of the subtotal ."
type: docs
weight: 7100
url: "/python-java/asposecells.api/subtotalsetting/"
keywords: "SubtotalSetting, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SubtotalSetting class

Represents the setting of the subtotal .

```python
class SubtotalSetting
```

## Methods

| Name | Description |
| --- | --- |
| [getGroupBy](#getgroupby)() | The field to group by, as a zero-based integer offset |
| [getSubtotalFunction](#getsubtotalfunction)() | The subtotal function. See ConsolidationFunction |
| [getSummaryBelowData](#getsummarybelowdata)() | Indicates whether add summary below data. |
| [getTotalList](#gettotallist)() | An array of zero-based field offsets, indicating the fields to which the subtotals are added. |

### getGroupBy() {#getgroupby}

The field to group by, as a zero-based integer offset

```python
def getGroupBy(self) -> int
```

**Returns:** int

### getSubtotalFunction() {#getsubtotalfunction}

The subtotal function. See ConsolidationFunction

```python
def getSubtotalFunction(self) -> int
```

**Returns:** int

### getSummaryBelowData() {#getsummarybelowdata}

Indicates whether add summary below data.

```python
def getSummaryBelowData(self) -> bool
```

**Returns:** bool

### getTotalList() {#gettotallist}

An array of zero-based field offsets, indicating the fields to which the subtotals are added.

```python
def getTotalList(self) -> list[int]
```

**Returns:** list[int]

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

