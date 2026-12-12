---
title: "DataBar Class"
linktitle: "DataBar"
articleTitle: "DataBar"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DataBar class. Describe the DataBar conditional formatting rule. This conditional formatting rule displays a gradated data bar in the range o..."
type: docs
weight: 1590
url: "/python-java/asposecells.api/databar/"
keywords: "DataBar, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DataBar class

Describe the DataBar conditional formatting rule. This conditional formatting rule displays a gradated data bar in the range of cells.

```python
class DataBar
```

## Methods

| Name | Description |
| --- | --- |
| [getAxisColor](#getaxiscolor)() | Gets the color of the axis for cells with conditional formatting as data bars. |
| [getAxisPosition](#getaxisposition)() | Gets the position of the axis of the data bars specified by a conditional formatting rule. See DataBarAxisPosition |
| [getBarBorder](#getbarborder)() | Gets an object that specifies the border of a data bar. |
| [getBarFillType](#getbarfilltype)() | Gets how a data bar is filled with color. See DataBarFillType |
| [getColor](#getcolor)() | Gets this DataBar's Color. |
| [getDirection](#getdirection)() | Gets the direction the databar is displayed. See TextDirectionType |
| [getMaxCfvo](#getmaxcfvo)() | Gets this DataBar's max value object. Cannot set null or CFValueObject with type FormatConditionValueType.Min to it. |
| [getMaxLength](#getmaxlength)() | Represents the max length of data bar . |
| [getMinCfvo](#getmincfvo)() | Gets this DataBar's min value object. Cannot set null or CFValueObject with type FormatConditionValueType.Max to it. |
| [getMinLength](#getminlength)() | Represents the min length of data bar . |
| [getNegativeBarFormat](#getnegativebarformat)() | Gets the NegativeBarFormat object associated with a data bar conditional formatting rule. |
| [getShowValue](#getshowvalue)() | Gets the flag indicating whether to show the values of the cells on which this data bar is applied. Default value is true. |
| [setAxisColor](#setaxiscolor)(Color) | Gets the color of the axis for cells with conditional formatting as data bars. |
| [setAxisPosition](#setaxisposition)(int) | Sets the position of the axis of the data bars specified by a conditional formatting rule. See DataBarAxisPosition |
| [setBarFillType](#setbarfilltype)(int) | Sets how a data bar is filled with color. See DataBarFillType |
| [setColor](#setcolor)(Color) | Sets this DataBar's Color. |
| [setDirection](#setdirection)(int) | Sets the direction the databar is displayed. See TextDirectionType |
| [setMaxLength](#setmaxlength)(int) | Represents the max length of data bar . |
| [setMinLength](#setminlength)(int) | Represents the min length of data bar . |
| [setShowValue](#setshowvalue)(bool) | Sets the flag indicating whether to show the values of the cells on which this data bar is applied. Default value is true. |
| [toImage](#toimage)(Cell, ImageOrPrintOptions) | Render data bar in cell to image byte array. |

### getAxisColor() {#getaxiscolor}

Gets the color of the axis for cells with conditional formatting as data bars.

```python
def getAxisColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getAxisPosition() {#getaxisposition}

Gets the position of the axis of the data bars specified by a conditional formatting rule. See DataBarAxisPosition

```python
def getAxisPosition(self) -> int
```

**Returns:** int

### getBarBorder() {#getbarborder}

Gets an object that specifies the border of a data bar.

```python
def getBarBorder(self) -> DataBarBorder
```

**Returns:** [DataBarBorder](../../../asposecells.api/databarborder/)

### getBarFillType() {#getbarfilltype}

Gets how a data bar is filled with color. See DataBarFillType

```python
def getBarFillType(self) -> int
```

**Returns:** int

### getColor() {#getcolor}

Gets this DataBar's Color.

```python
def getColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDirection() {#getdirection}

Gets the direction the databar is displayed. See TextDirectionType

```python
def getDirection(self) -> int
```

**Returns:** int

### getMaxCfvo() {#getmaxcfvo}

Gets this DataBar's max value object. Cannot set null or CFValueObject with type FormatConditionValueType.Min to it.

```python
def getMaxCfvo(self) -> ConditionalFormattingValue
```

**Returns:** [ConditionalFormattingValue](../../../asposecells.api/conditionalformattingvalue/)

### getMaxLength() {#getmaxlength}

Represents the max length of data bar .

```python
def getMaxLength(self) -> int
```

**Returns:** int

### getMinCfvo() {#getmincfvo}

Gets this DataBar's min value object. Cannot set null or CFValueObject with type FormatConditionValueType.Max to it.

```python
def getMinCfvo(self) -> ConditionalFormattingValue
```

**Returns:** [ConditionalFormattingValue](../../../asposecells.api/conditionalformattingvalue/)

### getMinLength() {#getminlength}

Represents the min length of data bar .

```python
def getMinLength(self) -> int
```

**Returns:** int

### getNegativeBarFormat() {#getnegativebarformat}

Gets the NegativeBarFormat object associated with a data bar conditional formatting rule.

```python
def getNegativeBarFormat(self) -> NegativeBarFormat
```

**Returns:** [NegativeBarFormat](../../../asposecells.api/negativebarformat/)

### getShowValue() {#getshowvalue}

Gets the flag indicating whether to show the values of the cells on which this data bar is applied. Default value is true.

```python
def getShowValue(self) -> bool
```

**Returns:** bool

### setAxisColor(Color) {#setaxiscolor}

Gets the color of the axis for cells with conditional formatting as data bars.

```python
def setAxisColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setAxisPosition(int) {#setaxisposition}

Sets the position of the axis of the data bars specified by a conditional formatting rule. See DataBarAxisPosition

```python
def setAxisPosition(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setBarFillType(int) {#setbarfilltype}

Sets how a data bar is filled with color. See DataBarFillType

```python
def setBarFillType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setColor(Color) {#setcolor}

Sets this DataBar's Color.

```python
def setColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setDirection(int) {#setdirection}

Sets the direction the databar is displayed. See TextDirectionType

```python
def setDirection(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMaxLength(int) {#setmaxlength}

Represents the max length of data bar .

```python
def setMaxLength(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMinLength(int) {#setminlength}

Represents the min length of data bar .

```python
def setMinLength(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShowValue(bool) {#setshowvalue}

Sets the flag indicating whether to show the values of the cells on which this data bar is applied. Default value is true.

```python
def setShowValue(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### toImage(Cell, ImageOrPrintOptions) {#toimage}

Render data bar in cell to image byte array.

```python
def toImage(self, cell : Cell, imgOpts : ImageOrPrintOptions) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| cell | Cell | Indicate the data bar in which cell to be rendered |
| imgOpts | ImageOrPrintOptions | ImageOrPrintOptions contains some property of output image |

**Returns:** list[int]

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

