---
title: "AutoFitterOptions Class"
linktitle: "AutoFitterOptions"
articleTitle: "AutoFitterOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AutoFitterOptions class. Represents all auto fitter options."
type: docs
weight: 250
url: "/python-java/asposecells.api/autofitteroptions/"
keywords: "AutoFitterOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AutoFitterOptions class

Represents all auto fitter options.

```python
class AutoFitterOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [AutoFitterOptions](#constructor)() | Initializes a new instance of the AutoFitterOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAutoFitMergedCells](#getautofitmergedcells)() | :deprecated: Use AutoFitterOptions.AutoFitMergedCellsType property, instead. |
| [getAutoFitMergedCellsType](#getautofitmergedcellstype)() | Gets the type of auto fitting row height of merged cells. See AutoFitMergedCellsType |
| [getAutoFitWrappedTextType](#getautofitwrappedtexttype)() | Gets the type of auto fitting wrapped text. See AutoFitWrappedTextType |
| [getDefaultEditLanguage](#getdefaulteditlanguage)() | Gets default edit language. See DefaultEditLanguage |
| [getForRendering](#getforrendering)() | Indicates whether fit for rendering purpose. |
| [getFormatStrategy](#getformatstrategy)() | Gets the formatted strategy. See CellValueFormatStrategy |
| [getIgnoreHidden](#getignorehidden)() | Ignores the hidden rows/columns. |
| [getMaxRowHeight](#getmaxrowheight)() | Gets the max row height(in unit of Point) when autofitting rows. |
| [getOnlyAuto](#getonlyauto)() | Indicates whether only fit the rows which height are not customed. |
| [setAutoFitMergedCells](#setautofitmergedcells)(bool) | :deprecated: Use AutoFitterOptions.AutoFitMergedCellsType property, instead. |
| [setAutoFitMergedCellsType](#setautofitmergedcellstype)(int) | Sets the type of auto fitting row height of merged cells. See AutoFitMergedCellsType |
| [setAutoFitWrappedTextType](#setautofitwrappedtexttype)(int) | Sets the type of auto fitting wrapped text. See AutoFitWrappedTextType |
| [setDefaultEditLanguage](#setdefaulteditlanguage)(int) | Sets default edit language. See DefaultEditLanguage |
| [setForRendering](#setforrendering)(bool) | Indicates whether fit for rendering purpose. |
| [setFormatStrategy](#setformatstrategy)(int) | Sets the formatted strategy. See CellValueFormatStrategy |
| [setIgnoreHidden](#setignorehidden)(bool) | Ignores the hidden rows/columns. |
| [setMaxRowHeight](#setmaxrowheight)(float) | Sets the max row height(in unit of Point) when autofitting rows. |
| [setOnlyAuto](#setonlyauto)(bool) | Indicates whether only fit the rows which height are not customed. |

### AutoFitterOptions() {#constructor}

Initializes a new instance of the AutoFitterOptions class.

### getAutoFitMergedCells() {#getautofitmergedcells}

:deprecated: Use AutoFitterOptions.AutoFitMergedCellsType property, instead.

```python
def getAutoFitMergedCells(self) -> bool
```

**Returns:** bool

### getAutoFitMergedCellsType() {#getautofitmergedcellstype}

Gets the type of auto fitting row height of merged cells. See AutoFitMergedCellsType

```python
def getAutoFitMergedCellsType(self) -> int
```

**Returns:** int

### getAutoFitWrappedTextType() {#getautofitwrappedtexttype}

Gets the type of auto fitting wrapped text. See AutoFitWrappedTextType

```python
def getAutoFitWrappedTextType(self) -> int
```

**Returns:** int

### getDefaultEditLanguage() {#getdefaulteditlanguage}

Gets default edit language. See DefaultEditLanguage

```python
def getDefaultEditLanguage(self) -> int
```

**Returns:** int

### getForRendering() {#getforrendering}

Indicates whether fit for rendering purpose.

```python
def getForRendering(self) -> bool
```

**Returns:** bool

### getFormatStrategy() {#getformatstrategy}

Gets the formatted strategy. See CellValueFormatStrategy

```python
def getFormatStrategy(self) -> int
```

**Returns:** int

### getIgnoreHidden() {#getignorehidden}

Ignores the hidden rows/columns.

```python
def getIgnoreHidden(self) -> bool
```

**Returns:** bool

### getMaxRowHeight() {#getmaxrowheight}

Gets the max row height(in unit of Point) when autofitting rows.

```python
def getMaxRowHeight(self) -> float
```

**Returns:** float

### getOnlyAuto() {#getonlyauto}

Indicates whether only fit the rows which height are not customed.

```python
def getOnlyAuto(self) -> bool
```

**Returns:** bool

### setAutoFitMergedCells(bool) {#setautofitmergedcells}

:deprecated: Use AutoFitterOptions.AutoFitMergedCellsType property, instead.

```python
def setAutoFitMergedCells(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutoFitMergedCellsType(int) {#setautofitmergedcellstype}

Sets the type of auto fitting row height of merged cells. See AutoFitMergedCellsType

```python
def setAutoFitMergedCellsType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setAutoFitWrappedTextType(int) {#setautofitwrappedtexttype}

Sets the type of auto fitting wrapped text. See AutoFitWrappedTextType

```python
def setAutoFitWrappedTextType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setDefaultEditLanguage(int) {#setdefaulteditlanguage}

Sets default edit language. See DefaultEditLanguage

```python
def setDefaultEditLanguage(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setForRendering(bool) {#setforrendering}

Indicates whether fit for rendering purpose.

```python
def setForRendering(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFormatStrategy(int) {#setformatstrategy}

Sets the formatted strategy. See CellValueFormatStrategy

```python
def setFormatStrategy(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setIgnoreHidden(bool) {#setignorehidden}

Ignores the hidden rows/columns.

```python
def setIgnoreHidden(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setMaxRowHeight(float) {#setmaxrowheight}

Sets the max row height(in unit of Point) when autofitting rows.

```python
def setMaxRowHeight(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setOnlyAuto(bool) {#setonlyauto}

Indicates whether only fit the rows which height are not customed.

```python
def setOnlyAuto(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

