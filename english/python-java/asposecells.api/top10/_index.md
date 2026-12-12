---
title: "Top10 Class"
linktitle: "Top10"
articleTitle: "Top10"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Top10 class. Describe the Top10 conditional formatting rule. This conditional formatting rule highlights cells whose values fall in the top N..."
type: docs
weight: 7730
url: "/python-java/asposecells.api/top10/"
keywords: "Top10, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Top10 class

Describe the Top10 conditional formatting rule. This conditional formatting rule highlights cells whose values fall in the top N or bottom N bracket, as specified.

```python
class Top10
```

## Constructors

| Name | Description |
| --- | --- |
| [Top10](#constructor)() | Initializes a new instance of the Top10 class. |

## Methods

| Name | Description |
| --- | --- |
| [getRank](#getrank)() | Gets the value of "n" in a "top/bottom n" conditional formatting rule. If IsPercent is true, the value must between 0 and 100. Otherwise it must between 0 and 1000. Default value is 10. |
| [isBottom](#isbottom)() | Gets whether a "top/bottom n" rule is a "bottom n" rule. Default value is false. |
| [isPercent](#ispercent)() | Gets whether a "top/bottom n" rule is a "top/bottom n percent" rule. Default value is false. |
| [setBottom](#setbottom)(bool) | Sets whether a "top/bottom n" rule is a "bottom n" rule. Default value is false. |
| [setPercent](#setpercent)(bool) | Sets whether a "top/bottom n" rule is a "top/bottom n percent" rule. Default value is false. |
| [setRank](#setrank)(int) | Sets the value of "n" in a "top/bottom n" conditional formatting rule. If IsPercent is true, the value must between 0 and 100. Otherwise it must between 0 and 1000. Default value is 10. |

### Top10() {#constructor}

Initializes a new instance of the Top10 class.

### getRank() {#getrank}

Gets the value of "n" in a "top/bottom n" conditional formatting rule. If IsPercent is true, the value must between 0 and 100. Otherwise it must between 0 and 1000. Default value is 10.

```python
def getRank(self) -> int
```

**Returns:** int

### isBottom() {#isbottom}

Gets whether a "top/bottom n" rule is a "bottom n" rule. Default value is false.

```python
def isBottom(self) -> bool
```

**Returns:** bool

### isPercent() {#ispercent}

Gets whether a "top/bottom n" rule is a "top/bottom n percent" rule. Default value is false.

```python
def isPercent(self) -> bool
```

**Returns:** bool

### setBottom(bool) {#setbottom}

Sets whether a "top/bottom n" rule is a "bottom n" rule. Default value is false.

```python
def setBottom(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPercent(bool) {#setpercent}

Sets whether a "top/bottom n" rule is a "top/bottom n percent" rule. Default value is false.

```python
def setPercent(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRank(int) {#setrank}

Sets the value of "n" in a "top/bottom n" conditional formatting rule. If IsPercent is true, the value must between 0 and 100. Otherwise it must between 0 and 1000. Default value is 10.

```python
def setRank(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

