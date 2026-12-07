---
title: "Timeline Class"
linktitle: "Timeline"
articleTitle: "Timeline"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Timeline class. Summary description of Timeline View Due to MS Excel, Excel 2003 does not support Timeline"
type: docs
weight: 7650
url: "/python-java/asposecells.api/timeline/"
keywords: "Timeline, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Timeline class

Summary description of Timeline View Due to MS Excel, Excel 2003 does not support Timeline

```python
class Timeline
```

## Methods

| Name | Description |
| --- | --- |
| [getCaption](#getcaption)() | Gets the caption of this Timeline. |
| [getCurrentLevel](#getcurrentlevel)() | The current time level of the Timeline. See TimelineLevelType |
| [getHeightPixel](#getheightpixel)() | :deprecated: Use Shape.Height property instead. |
| [getLeftPixel](#getleftpixel)() | :deprecated: Use Shape.Left property instead. |
| [getName](#getname)() | Returns or sets the name of the specified Timeline |
| [getSelectedDateTimeRange](#getselecteddatetimerange)() | Gets the selected range of date time. |
| [getSelectionLevel](#getselectionlevel)() | Gets the time level at which the current selection was made for the Timeline. See TimelineLevelType |
| [getShape](#getshape)() | Returns the TimelineShape object associated with this Timeline. |
| [getShowHeader](#getshowheader)() | Indicates whether to display the header of this timeline. |
| [getShowHorizontalScrollbar](#getshowhorizontalscrollbar)() | Indicates whether to display the horizontal scroll bar. |
| [getShowSelectionLabel](#getshowselectionlabel)() | Indicates whether to display the selction label. |
| [getShowTimeLevel](#getshowtimelevel)() | Indicates whether to display the drop-down selection box of the time level. |
| [getStartDate](#getstartdate)() | Gets the start date of the timespan scrolling position of this Timeline. |
| [getTopPixel](#gettoppixel)() | :deprecated: Use Shape.Top property instead. |
| [getWidthPixel](#getwidthpixel)() | :deprecated: Use Shape.Width property instead. |
| [select](#select)(DateTime, DateTime, bool) | Select item between the date time. |
| [setCaption](#setcaption)(str) | Sets the caption of this Timeline. |
| [setCurrentLevel](#setcurrentlevel)(int) | The current time level of the Timeline. See TimelineLevelType |
| [setHeightPixel](#setheightpixel)(int) | :deprecated: Use Shape.Height property instead. |
| [setLeftPixel](#setleftpixel)(int) | :deprecated: Use Shape.Left property instead. |
| [setName](#setname)(str) | Returns or sets the name of the specified Timeline |
| [setSelectionLevel](#setselectionlevel)(int) | Sets the time level at which the current selection was made for the Timeline. See TimelineLevelType |
| [setShowHeader](#setshowheader)(bool) | Indicates whether to display the header of this timeline. |
| [setShowHorizontalScrollbar](#setshowhorizontalscrollbar)(bool) | Indicates whether to display the horizontal scroll bar. |
| [setShowSelectionLabel](#setshowselectionlabel)(bool) | Indicates whether to display the selction label. |
| [setShowTimeLevel](#setshowtimelevel)(bool) | Indicates whether to display the drop-down selection box of the time level. |
| [setStartDate](#setstartdate)(DateTime) | Sets the start date of the timespan scrolling position of this Timeline. |
| [setTopPixel](#settoppixel)(int) | :deprecated: Use Shape.Top property instead. |
| [setWidthPixel](#setwidthpixel)(int) | :deprecated: Use Shape.Width property instead. |

### getCaption() {#getcaption}

Gets the caption of this Timeline.

```python
def getCaption(self) -> str
```

**Returns:** str

### getCurrentLevel() {#getcurrentlevel}

The current time level of the Timeline. See TimelineLevelType

```python
def getCurrentLevel(self) -> int
```

**Returns:** int

### getHeightPixel() {#getheightpixel}

:deprecated: Use Shape.Height property instead.

```python
def getHeightPixel(self) -> int
```

**Returns:** int

### getLeftPixel() {#getleftpixel}

:deprecated: Use Shape.Left property instead.

```python
def getLeftPixel(self) -> int
```

**Returns:** int

### getName() {#getname}

Returns or sets the name of the specified Timeline

```python
def getName(self) -> str
```

**Returns:** str

### getSelectedDateTimeRange() {#getselecteddatetimerange}

Gets the selected range of date time.

```python
def getSelectedDateTimeRange(self) -> list[DateTime]
```

**Returns:** list[DateTime]

### getSelectionLevel() {#getselectionlevel}

Gets the time level at which the current selection was made for the Timeline. See TimelineLevelType

```python
def getSelectionLevel(self) -> int
```

**Returns:** int

### getShape() {#getshape}

Returns the TimelineShape object associated with this Timeline.

```python
def getShape(self) -> TimelineShape
```

**Returns:** [TimelineShape](../../../asposecells.api/timelineshape/)

### getShowHeader() {#getshowheader}

Indicates whether to display the header of this timeline.

```python
def getShowHeader(self) -> bool
```

**Returns:** bool

### getShowHorizontalScrollbar() {#getshowhorizontalscrollbar}

Indicates whether to display the horizontal scroll bar.

```python
def getShowHorizontalScrollbar(self) -> bool
```

**Returns:** bool

### getShowSelectionLabel() {#getshowselectionlabel}

Indicates whether to display the selction label.

```python
def getShowSelectionLabel(self) -> bool
```

**Returns:** bool

### getShowTimeLevel() {#getshowtimelevel}

Indicates whether to display the drop-down selection box of the time level.

```python
def getShowTimeLevel(self) -> bool
```

**Returns:** bool

### getStartDate() {#getstartdate}

Gets the start date of the timespan scrolling position of this Timeline.

```python
def getStartDate(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### getTopPixel() {#gettoppixel}

:deprecated: Use Shape.Top property instead.

```python
def getTopPixel(self) -> int
```

**Returns:** int

### getWidthPixel() {#getwidthpixel}

:deprecated: Use Shape.Width property instead.

```python
def getWidthPixel(self) -> int
```

**Returns:** int

### select(DateTime, DateTime, bool) {#select}

Select item between the date time.

```python
def select(self, start : DateTime, end : DateTime, calculate : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | DateTime | The start date time |
| end | DateTime | The end date time |
| calculate | bool | Indicates whether to calculate relative pivot tables |

**Returns:** None

### setCaption(str) {#setcaption}

Sets the caption of this Timeline.

```python
def setCaption(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCurrentLevel(int) {#setcurrentlevel}

The current time level of the Timeline. See TimelineLevelType

```python
def setCurrentLevel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHeightPixel(int) {#setheightpixel}

:deprecated: Use Shape.Height property instead.

```python
def setHeightPixel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLeftPixel(int) {#setleftpixel}

:deprecated: Use Shape.Left property instead.

```python
def setLeftPixel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setName(str) {#setname}

Returns or sets the name of the specified Timeline

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSelectionLevel(int) {#setselectionlevel}

Sets the time level at which the current selection was made for the Timeline. See TimelineLevelType

```python
def setSelectionLevel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShowHeader(bool) {#setshowheader}

Indicates whether to display the header of this timeline.

```python
def setShowHeader(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowHorizontalScrollbar(bool) {#setshowhorizontalscrollbar}

Indicates whether to display the horizontal scroll bar.

```python
def setShowHorizontalScrollbar(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowSelectionLabel(bool) {#setshowselectionlabel}

Indicates whether to display the selction label.

```python
def setShowSelectionLabel(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowTimeLevel(bool) {#setshowtimelevel}

Indicates whether to display the drop-down selection box of the time level.

```python
def setShowTimeLevel(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setStartDate(DateTime) {#setstartdate}

Sets the start date of the timespan scrolling position of this Timeline.

```python
def setStartDate(self, value : DateTime) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DateTime |  |

**Returns:** None

### setTopPixel(int) {#settoppixel}

:deprecated: Use Shape.Top property instead.

```python
def setTopPixel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setWidthPixel(int) {#setwidthpixel}

:deprecated: Use Shape.Width property instead.

```python
def setWidthPixel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

