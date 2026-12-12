---
title: "DrawObject Class"
linktitle: "DrawObject"
articleTitle: "DrawObject"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DrawObject class. DrawObject will be initialized and returned when rendering."
type: docs
weight: 2030
url: "/python-java/asposecells.api/drawobject/"
keywords: "DrawObject, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DrawObject class

DrawObject will be initialized and returned when rendering.

```python
class DrawObject
```

## Methods

| Name | Description |
| --- | --- |
| [getCell](#getcell)() | Indicates the Cell object when rendering. All properties of cell can be accessed. |
| [getCurrentPage](#getcurrentpage)() | Indicates the page index of DrawObject. Page index is based on zero. One Sheet contains several pages when rendering. |
| [getImageBytes](#getimagebytes)() | Indicates image bytes of rendered Chart, Shape when rendering. |
| [getShape](#getshape)() | Indicates the Shape object when rendering. All properties of shape can be accessed. |
| [getSheetIndex](#getsheetindex)() | Indicates current sheet index of DrawObject. |
| [getTotalPages](#gettotalpages)() | Indicates total pages in current rendering. |
| [getType](#gettype)() | Indicates the type of DrawObject. See DrawObjectEnum |

### getCell() {#getcell}

Indicates the Cell object when rendering. All properties of cell can be accessed.

```python
def getCell(self) -> Cell
```

**Returns:** [Cell](../../../asposecells.api/cell/)

### getCurrentPage() {#getcurrentpage}

Indicates the page index of DrawObject. Page index is based on zero. One Sheet contains several pages when rendering.

```python
def getCurrentPage(self) -> int
```

**Returns:** int

### getImageBytes() {#getimagebytes}

Indicates image bytes of rendered Chart, Shape when rendering.

```python
def getImageBytes(self) -> list[int]
```

**Returns:** list[int]

### getShape() {#getshape}

Indicates the Shape object when rendering. All properties of shape can be accessed.

```python
def getShape(self) -> Shape
```

**Returns:** [Shape](../../../asposecells.api/shape/)

### getSheetIndex() {#getsheetindex}

Indicates current sheet index of DrawObject.

```python
def getSheetIndex(self) -> int
```

**Returns:** int

### getTotalPages() {#gettotalpages}

Indicates total pages in current rendering.

```python
def getTotalPages(self) -> int
```

**Returns:** int

### getType() {#gettype}

Indicates the type of DrawObject. See DrawObjectEnum

```python
def getType(self) -> int
```

**Returns:** int

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

