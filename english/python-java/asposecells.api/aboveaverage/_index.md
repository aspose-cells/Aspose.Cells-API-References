---
title: "AboveAverage Class"
linktitle: "AboveAverage"
articleTitle: "AboveAverage"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AboveAverage class. Describe the AboveAverage conditional formatting rule. This conditional formatting rule highlights cells that are above o..."
type: docs
weight: 20
url: "/python-java/asposecells.api/aboveaverage/"
keywords: "AboveAverage, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AboveAverage class

Describe the AboveAverage conditional formatting rule. This conditional formatting rule highlights cells that are above or below the average for all values in the range.

```python
class AboveAverage
```

## Constructors

| Name | Description |
| --- | --- |
| [AboveAverage](#constructor)() | Initializes a new instance of the AboveAverage class. |

## Methods

| Name | Description |
| --- | --- |
| [getStdDev](#getstddev)() | Gets the number of standard deviations to include above or below the average in the conditional formatting rule. The input value must between 0 and 3 (include 0 and 3). Setting this value to 0 means stdDev is not set. The default value is 0. |
| [isAboveAverage](#isaboveaverage)() | Gets the flag indicating whether the rule is an "above average" rule. 'true' indicates 'above average'. Default value is true. |
| [isEqualAverage](#isequalaverage)() | Gets the flag indicating whether the 'aboveAverage' and 'belowAverage' criteria is inclusive of the average itself, or exclusive of that value. 'true' indicates to include the average value in the criteria. Default value is false. |
| [setAboveAverage](#setaboveaverage)(bool) | Sets the flag indicating whether the rule is an "above average" rule. 'true' indicates 'above average'. Default value is true. |
| [setEqualAverage](#setequalaverage)(bool) | Sets the flag indicating whether the 'aboveAverage' and 'belowAverage' criteria is inclusive of the average itself, or exclusive of that value. 'true' indicates to include the average value in the criteria. Default value is false. |
| [setStdDev](#setstddev)(int) | Sets the number of standard deviations to include above or below the average in the conditional formatting rule. The input value must between 0 and 3 (include 0 and 3). Setting this value to 0 means stdDev is not set. The default value is 0. |

### AboveAverage() {#constructor}

Initializes a new instance of the AboveAverage class.

### getStdDev() {#getstddev}

Gets the number of standard deviations to include above or below the average in the conditional formatting rule. The input value must between 0 and 3 (include 0 and 3). Setting this value to 0 means stdDev is not set. The default value is 0.

```python
def getStdDev(self) -> int
```

**Returns:** int

### isAboveAverage() {#isaboveaverage}

Gets the flag indicating whether the rule is an "above average" rule. 'true' indicates 'above average'. Default value is true.

```python
def isAboveAverage(self) -> bool
```

**Returns:** bool

### isEqualAverage() {#isequalaverage}

Gets the flag indicating whether the 'aboveAverage' and 'belowAverage' criteria is inclusive of the average itself, or exclusive of that value. 'true' indicates to include the average value in the criteria. Default value is false.

```python
def isEqualAverage(self) -> bool
```

**Returns:** bool

### setAboveAverage(bool) {#setaboveaverage}

Sets the flag indicating whether the rule is an "above average" rule. 'true' indicates 'above average'. Default value is true.

```python
def setAboveAverage(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEqualAverage(bool) {#setequalaverage}

Sets the flag indicating whether the 'aboveAverage' and 'belowAverage' criteria is inclusive of the average itself, or exclusive of that value. 'true' indicates to include the average value in the criteria. Default value is false.

```python
def setEqualAverage(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setStdDev(int) {#setstddev}

Sets the number of standard deviations to include above or below the average in the conditional formatting rule. The input value must between 0 and 3 (include 0 and 3). Setting this value to 0 means stdDev is not set. The default value is 0.

```python
def setStdDev(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

