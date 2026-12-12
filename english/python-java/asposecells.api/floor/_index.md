---
title: "Floor Class"
linktitle: "Floor"
articleTitle: "Floor"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Floor class. Encapsulates the object that represents the floor of a 3-D chart."
type: docs
weight: 2640
url: "/python-java/asposecells.api/floor/"
keywords: "Floor, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Floor class

Encapsulates the object that represents the floor of a 3-D chart.

```python
class Floor : Area
```

## Methods

| Name | Description |
| --- | --- |
| [getBackgroundColor](../../asposecells.api/area/#getbackgroundcolor)() | Gets the background Color of the Area. |
| [getBorder](#getborder)() | Gets the border Line. |
| [getFillFormat](../../asposecells.api/area/#getfillformat)() | Represents a Area.getFillFormat() object that contains fill formatting properties for the specified chart or shape. |
| [getForegroundColor](../../asposecells.api/area/#getforegroundcolor)() | Gets the foreground Color. |
| [getFormatting](../../asposecells.api/area/#getformatting)() | Represents the formatting of the area. See FormattingType |
| [getInvertIfNegative](../../asposecells.api/area/#getinvertifnegative)() | If the property is true and the value of chart point is a negative number, the foreground color and background color will be exchanged. |
| [getTransparency](../../asposecells.api/area/#gettransparency)() | Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear). |
| [setBackgroundColor](../../asposecells.api/area/#setbackgroundcolor)(Color) | Sets the background Color of the Area. |
| [setBorder](#setborder)(Line) | Sets the border Line. |
| [setForegroundColor](../../asposecells.api/area/#setforegroundcolor)(Color) | Sets the foreground Color. |
| [setFormatting](../../asposecells.api/area/#setformatting)(int) | Represents the formatting of the area. See FormattingType |
| [setInvertIfNegative](../../asposecells.api/area/#setinvertifnegative)(bool) | If the property is true and the value of chart point is a negative number, the foreground color and background color will be exchanged. |
| [setTransparency](../../asposecells.api/area/#settransparency)(float) | Returns or sets the degree of transparency of the area as a value from 0.0 (opaque) through 1.0 (clear). |

### getBorder() {#getborder}

Gets the border Line.

```python
def getBorder(self) -> Line
```

**Returns:** [Line](../../../asposecells.api/line/)

### setBorder(Line) {#setborder}

Sets the border Line.

```python
def setBorder(self, value : Line) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Line |  |

**Returns:** None

### See Also

* class [Area](../area/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

