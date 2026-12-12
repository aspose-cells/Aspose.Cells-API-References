---
title: "Slicer Class"
linktitle: "Slicer"
articleTitle: "Slicer"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Slicer class. summary description of Slicer View"
type: docs
weight: 6660
url: "/python-java/asposecells.api/slicer/"
keywords: "Slicer, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Slicer class

summary description of Slicer View

```python
class Slicer
```

## Methods

| Name | Description |
| --- | --- |
| [addPivotConnection](#addpivotconnection)(PivotTable) | Adds PivotTable connection. |
| [clearFilter](#clearfilter)() | Remove filters |
| [getAlternativeText](#getalternativetext)() | :deprecated: Use Shape.AlternativeText property instead. |
| [getCaption](#getcaption)() | Returns or sets the caption of the specified slicer. |
| [getCaptionVisible](#getcaptionvisible)() | :deprecated: Use Slicer.ShowCaption property instead. |
| [getColumnWidth](#getcolumnwidth)() | Returns or sets the width of each column in the slicer in unit of points. |
| [getColumnWidthPixel](#getcolumnwidthpixel)() | Gets the width of聽each column in聽the slicer, in unit of聽pixels.聽 |
| [getFirstItemIndex](#getfirstitemindex)() | Specifies the zero-based index of the first slicer item. |
| [getHeight](#getheight)() | :deprecated: Use Shape.HeightPt property instead. |
| [getHeightPixel](#getheightpixel)() | :deprecated: Use Shape.Height property instead. |
| [getLeftPixel](#getleftpixel)() | :deprecated: Use Shape.Left property instead. |
| [getLockedAspectRatio](#getlockedaspectratio)() | :deprecated: Use Shape.IsLockAspectRatio property instead. |
| [getLockedPosition](#getlockedposition)() | Indicates whether the specified slicer can be moved or resized by using the user interface. |
| [getName](#getname)() | Returns or sets the name of the specified slicer |
| [getNumberOfColumns](#getnumberofcolumns)() | Returns or sets the number of columns in the slicer. The default value is 1. |
| [getParent](#getparent)() | :deprecated: Use Slicer.Worksheet property instead. |
| [getPlacement](#getplacement)() | :deprecated: Use Shape.Placement property instead. |
| [getRowHeight](#getrowheight)() | Returns or sets the height of each row in the specified slicer in unit of points. |
| [getRowHeightPixel](#getrowheightpixel)() | Returns or sets the height of each row in the specified slicer, in unit of pixels. |
| [getShape](#getshape)() | Returns the Shape object associated with the specified slicer. Read-only. |
| [getShowAllItems](#getshowallitems)() | Indicates whether to show all items even if there are no data or they are deleted. Default value is true; |
| [getShowCaption](#getshowcaption)() | Indicates whether the header of the slicer is visible. The default value is true |
| [getShowMissing](#getshowmissing)() | Indicates whether to show items deteleted from the data source. |
| [getShowTypeOfItemsWithNoData](#getshowtypeofitemswithnodata)() | Indicates whether to show items deteleted from the data source. See ItemsWithNoDataShowMode |
| [getSlicerCache](#getslicercache)() | Returns the SlicerCache object associated with the slicer. Read-only. |
| [getSortOrderType](#getsortordertype)() | Indicates the type of sorting items. See SortOrder |
| [getStyleType](#getstyletype)() | Specify the type of Built-in slicer style. The default type is SlicerStyleLight1. See SlicerStyleType |
| [getTitle](#gettitle)() | :deprecated: Use Shape.Title property instead. |
| [getTopPixel](#gettoppixel)() | :deprecated: Use Shape.Top property instead. |
| [getWidth](#getwidth)() | :deprecated: Use Shape.WidthPt property instead. |
| [getWidthPixel](#getwidthpixel)() | :deprecated: Use Shape.Width property instead. |
| [getWorksheet](#getworksheet)() | Returns the Slicer.getWorksheet() object which contains this slicer. Read-only. |
| [isLocked](#islocked)() | :deprecated: Use Shape.IsLocked property instead. |
| [isPrintable](#isprintable)() | :deprecated: Use Shape.IsPrintable property instead. |
| [refresh](#refresh)() | Refreshing the items of the slicer from the associated pivot tables. |
| [removePivotConnection](#removepivotconnection)(PivotTable) | Removes PivotTable connection. |
| [selectItems](#selectitems)(list[str], bool) | labels: Selected labels. |
| [setAlternativeText](#setalternativetext)(str) | :deprecated: Use Shape.AlternativeText property instead. |
| [setCaption](#setcaption)(str) | Returns or sets the caption of the specified slicer. |
| [setCaptionVisible](#setcaptionvisible)(bool) | :deprecated: Use Slicer.ShowCaption property instead. |
| [setColumnWidth](#setcolumnwidth)(float) | Returns or sets the width of each column in the slicer in unit of points. |
| [setColumnWidthPixel](#setcolumnwidthpixel)(int) | Sets the width of聽each column in聽the slicer, in unit of聽pixels.聽 |
| [setFirstItemIndex](#setfirstitemindex)(int) | Specifies the zero-based index of the first slicer item. |
| [setHeight](#setheight)(float) | :deprecated: Use Shape.HeightPt property instead. |
| [setHeightPixel](#setheightpixel)(int) | :deprecated: Use Shape.Height property instead. |
| [setLeftPixel](#setleftpixel)(int) | :deprecated: Use Shape.Left property instead. |
| [setLocked](#setlocked)(bool) | :deprecated: Use Shape.IsLocked property instead. |
| [setLockedAspectRatio](#setlockedaspectratio)(bool) | :deprecated: Use Shape.IsLockAspectRatio property instead. |
| [setLockedPosition](#setlockedposition)(bool) | Indicates whether the specified slicer can be moved or resized by using the user interface. |
| [setName](#setname)(str) | Returns or sets the name of the specified slicer |
| [setNumberOfColumns](#setnumberofcolumns)(int) | Returns or sets the number of columns in the slicer. The default value is 1. |
| [setPlacement](#setplacement)(int) | :deprecated: Use Shape.Placement property instead. |
| [setPrintable](#setprintable)(bool) | :deprecated: Use Shape.IsPrintable property instead. |
| [setRowHeight](#setrowheight)(float) | Returns or sets the height of each row in the specified slicer in unit of points. |
| [setRowHeightPixel](#setrowheightpixel)(int) | Returns or sets the height of each row in the specified slicer, in unit of pixels. |
| [setShowAllItems](#setshowallitems)(bool) | Indicates whether to show all items even if there are no data or they are deleted. Default value is true; |
| [setShowCaption](#setshowcaption)(bool) | Indicates whether the header of the slicer is visible. The default value is true |
| [setShowMissing](#setshowmissing)(bool) | Indicates whether to show items deteleted from the data source. |
| [setShowTypeOfItemsWithNoData](#setshowtypeofitemswithnodata)(int) | Indicates whether to show items deteleted from the data source. See ItemsWithNoDataShowMode |
| [setSortOrderType](#setsortordertype)(int) | Indicates the type of sorting items. See SortOrder |
| [setStyleType](#setstyletype)(int) | Specify the type of Built-in slicer style. The default type is SlicerStyleLight1. See SlicerStyleType |
| [setTitle](#settitle)(str) | :deprecated: Use Shape.Title property instead. |
| [setTopPixel](#settoppixel)(int) | :deprecated: Use Shape.Top property instead. |
| [setWidth](#setwidth)(float) | :deprecated: Use Shape.WidthPt property instead. |
| [setWidthPixel](#setwidthpixel)(int) | :deprecated: Use Shape.Width property instead. |
| [unselectItems](#unselectitems)(list[str]) | Remove selected filter labels. |

### addPivotConnection(PivotTable) {#addpivotconnection}

Adds PivotTable connection.

```python
def addPivotConnection(self, pivot : PivotTable) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | The PivotTable object |

**Returns:** None

### clearFilter() {#clearfilter}

Remove filters

```python
def clearFilter(self) -> None
```

**Returns:** None

### getAlternativeText() {#getalternativetext}

:deprecated: Use Shape.AlternativeText property instead.

```python
def getAlternativeText(self) -> str
```

**Returns:** str

### getCaption() {#getcaption}

Returns or sets the caption of the specified slicer.

```python
def getCaption(self) -> str
```

**Returns:** str

### getCaptionVisible() {#getcaptionvisible}

:deprecated: Use Slicer.ShowCaption property instead.

```python
def getCaptionVisible(self) -> bool
```

**Returns:** bool

### getColumnWidth() {#getcolumnwidth}

Returns or sets the width of each column in the slicer in unit of points.

```python
def getColumnWidth(self) -> float
```

**Returns:** float

### getColumnWidthPixel() {#getcolumnwidthpixel}

Gets the width of聽each column in聽the slicer, in unit of聽pixels.聽

```python
def getColumnWidthPixel(self) -> int
```

**Returns:** int

### getFirstItemIndex() {#getfirstitemindex}

Specifies the zero-based index of the first slicer item.

```python
def getFirstItemIndex(self) -> int
```

**Returns:** int

### getHeight() {#getheight}

:deprecated: Use Shape.HeightPt property instead.

```python
def getHeight(self) -> float
```

**Returns:** float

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

### getLockedAspectRatio() {#getlockedaspectratio}

:deprecated: Use Shape.IsLockAspectRatio property instead.

```python
def getLockedAspectRatio(self) -> bool
```

**Returns:** bool

### getLockedPosition() {#getlockedposition}

Indicates whether the specified slicer can be moved or resized by using the user interface.

```python
def getLockedPosition(self) -> bool
```

**Returns:** bool

### getName() {#getname}

Returns or sets the name of the specified slicer

```python
def getName(self) -> str
```

**Returns:** str

### getNumberOfColumns() {#getnumberofcolumns}

Returns or sets the number of columns in the slicer. The default value is 1.

```python
def getNumberOfColumns(self) -> int
```

**Returns:** int

### getParent() {#getparent}

:deprecated: Use Slicer.Worksheet property instead.

```python
def getParent(self) -> Worksheet
```

**Returns:** [Worksheet](../../../asposecells.api/worksheet/)

### getPlacement() {#getplacement}

:deprecated: Use Shape.Placement property instead.

```python
def getPlacement(self) -> int
```

**Returns:** int

### getRowHeight() {#getrowheight}

Returns or sets the height of each row in the specified slicer in unit of points.

```python
def getRowHeight(self) -> float
```

**Returns:** float

### getRowHeightPixel() {#getrowheightpixel}

Returns or sets the height of each row in the specified slicer, in unit of pixels.

```python
def getRowHeightPixel(self) -> int
```

**Returns:** int

### getShape() {#getshape}

Returns the Shape object associated with the specified slicer. Read-only.

```python
def getShape(self) -> SlicerShape
```

**Returns:** [SlicerShape](../../../asposecells.api/slicershape/)

### getShowAllItems() {#getshowallitems}

Indicates whether to show all items even if there are no data or they are deleted. Default value is true;

```python
def getShowAllItems(self) -> bool
```

**Returns:** bool

### getShowCaption() {#getshowcaption}

Indicates whether the header of the slicer is visible. The default value is true

```python
def getShowCaption(self) -> bool
```

**Returns:** bool

### getShowMissing() {#getshowmissing}

Indicates whether to show items deteleted from the data source.

```python
def getShowMissing(self) -> bool
```

**Returns:** bool

### getShowTypeOfItemsWithNoData() {#getshowtypeofitemswithnodata}

Indicates whether to show items deteleted from the data source. See ItemsWithNoDataShowMode

```python
def getShowTypeOfItemsWithNoData(self) -> int
```

**Returns:** int

### getSlicerCache() {#getslicercache}

Returns the SlicerCache object associated with the slicer. Read-only.

```python
def getSlicerCache(self) -> SlicerCache
```

**Returns:** [SlicerCache](../../../asposecells.api/slicercache/)

### getSortOrderType() {#getsortordertype}

Indicates the type of sorting items. See SortOrder

```python
def getSortOrderType(self) -> int
```

**Returns:** int

### getStyleType() {#getstyletype}

Specify the type of Built-in slicer style. The default type is SlicerStyleLight1. See SlicerStyleType

```python
def getStyleType(self) -> int
```

**Returns:** int

### getTitle() {#gettitle}

:deprecated: Use Shape.Title property instead.

```python
def getTitle(self) -> str
```

**Returns:** str

### getTopPixel() {#gettoppixel}

:deprecated: Use Shape.Top property instead.

```python
def getTopPixel(self) -> int
```

**Returns:** int

### getWidth() {#getwidth}

:deprecated: Use Shape.WidthPt property instead.

```python
def getWidth(self) -> float
```

**Returns:** float

### getWidthPixel() {#getwidthpixel}

:deprecated: Use Shape.Width property instead.

```python
def getWidthPixel(self) -> int
```

**Returns:** int

### getWorksheet() {#getworksheet}

Returns the Slicer.getWorksheet() object which contains this slicer. Read-only.

```python
def getWorksheet(self) -> Worksheet
```

**Returns:** [Worksheet](../../../asposecells.api/worksheet/)

### isLocked() {#islocked}

:deprecated: Use Shape.IsLocked property instead.

```python
def isLocked(self) -> bool
```

**Returns:** bool

### isPrintable() {#isprintable}

:deprecated: Use Shape.IsPrintable property instead.

```python
def isPrintable(self) -> bool
```

**Returns:** bool

### refresh() {#refresh}

Refreshing the items of the slicer from the associated pivot tables.

```python
def refresh(self) -> None
```

**Returns:** None

### removePivotConnection(PivotTable) {#removepivotconnection}

Removes PivotTable connection.

```python
def removePivotConnection(self, pivot : PivotTable) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivot | PivotTable | The PivotTable object |

**Returns:** None

### selectItems(list[str], bool) {#selectitems}

labels: Selected labels.

```python
def selectItems(self, labels : list[str], append : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| labels | list[str] | Selected labels. |
| append | bool |  |

**Returns:** None

### setAlternativeText(str) {#setalternativetext}

:deprecated: Use Shape.AlternativeText property instead.

```python
def setAlternativeText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCaption(str) {#setcaption}

Returns or sets the caption of the specified slicer.

```python
def setCaption(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCaptionVisible(bool) {#setcaptionvisible}

:deprecated: Use Slicer.ShowCaption property instead.

```python
def setCaptionVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setColumnWidth(float) {#setcolumnwidth}

Returns or sets the width of each column in the slicer in unit of points.

```python
def setColumnWidth(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setColumnWidthPixel(int) {#setcolumnwidthpixel}

Sets the width of聽each column in聽the slicer, in unit of聽pixels.聽

```python
def setColumnWidthPixel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFirstItemIndex(int) {#setfirstitemindex}

Specifies the zero-based index of the first slicer item.

```python
def setFirstItemIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHeight(float) {#setheight}

:deprecated: Use Shape.HeightPt property instead.

```python
def setHeight(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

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

### setLocked(bool) {#setlocked}

:deprecated: Use Shape.IsLocked property instead.

```python
def setLocked(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLockedAspectRatio(bool) {#setlockedaspectratio}

:deprecated: Use Shape.IsLockAspectRatio property instead.

```python
def setLockedAspectRatio(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLockedPosition(bool) {#setlockedposition}

Indicates whether the specified slicer can be moved or resized by using the user interface.

```python
def setLockedPosition(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setName(str) {#setname}

Returns or sets the name of the specified slicer

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNumberOfColumns(int) {#setnumberofcolumns}

Returns or sets the number of columns in the slicer. The default value is 1.

```python
def setNumberOfColumns(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPlacement(int) {#setplacement}

:deprecated: Use Shape.Placement property instead.

```python
def setPlacement(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPrintable(bool) {#setprintable}

:deprecated: Use Shape.IsPrintable property instead.

```python
def setPrintable(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRowHeight(float) {#setrowheight}

Returns or sets the height of each row in the specified slicer in unit of points.

```python
def setRowHeight(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setRowHeightPixel(int) {#setrowheightpixel}

Returns or sets the height of each row in the specified slicer, in unit of pixels.

```python
def setRowHeightPixel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShowAllItems(bool) {#setshowallitems}

Indicates whether to show all items even if there are no data or they are deleted. Default value is true;

```python
def setShowAllItems(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowCaption(bool) {#setshowcaption}

Indicates whether the header of the slicer is visible. The default value is true

```python
def setShowCaption(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowMissing(bool) {#setshowmissing}

Indicates whether to show items deteleted from the data source.

```python
def setShowMissing(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowTypeOfItemsWithNoData(int) {#setshowtypeofitemswithnodata}

Indicates whether to show items deteleted from the data source. See ItemsWithNoDataShowMode

```python
def setShowTypeOfItemsWithNoData(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSortOrderType(int) {#setsortordertype}

Indicates the type of sorting items. See SortOrder

```python
def setSortOrderType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStyleType(int) {#setstyletype}

Specify the type of Built-in slicer style. The default type is SlicerStyleLight1. See SlicerStyleType

```python
def setStyleType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTitle(str) {#settitle}

:deprecated: Use Shape.Title property instead.

```python
def setTitle(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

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

### setWidth(float) {#setwidth}

:deprecated: Use Shape.WidthPt property instead.

```python
def setWidth(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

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

### unselectItems(list[str]) {#unselectitems}

Remove selected filter labels.

```python
def unselectItems(self, labels : list[str]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| labels | list[str] | The labels. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

