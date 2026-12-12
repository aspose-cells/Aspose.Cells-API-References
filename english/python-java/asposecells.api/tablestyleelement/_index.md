---
title: "TableStyleElement Class"
linktitle: "TableStyleElement"
articleTitle: "TableStyleElement"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TableStyleElement class. Represents the element of the table style."
type: docs
weight: 7180
url: "/python-java/asposecells.api/tablestyleelement/"
keywords: "TableStyleElement, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TableStyleElement class

Represents the element of the table style.

```python
class TableStyleElement
```

## Methods

| Name | Description |
| --- | --- |
| [getElementStyle](#getelementstyle)() | Gets the element style. |
| [getSize](#getsize)() | Number of rows or columns in a single band of striping. Applies only when type is firstRowStripe, secondRowStripe, firstColumnStripe, or secondColumnStripe. |
| [getType](#gettype)() | Gets the element type. See TableStyleElementType |
| [setElementStyle](#setelementstyle)(Style) | Sets the element style. |
| [setSize](#setsize)(int) | Number of rows or columns in a single band of striping. Applies only when type is firstRowStripe, secondRowStripe, firstColumnStripe, or secondColumnStripe. |

### getElementStyle() {#getelementstyle}

Gets the element style.

```python
def getElementStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getSize() {#getsize}

Number of rows or columns in a single band of striping. Applies only when type is firstRowStripe, secondRowStripe, firstColumnStripe, or secondColumnStripe.

```python
def getSize(self) -> int
```

**Returns:** int

### getType() {#gettype}

Gets the element type. See TableStyleElementType

```python
def getType(self) -> int
```

**Returns:** int

### setElementStyle(Style) {#setelementstyle}

Sets the element style.

```python
def setElementStyle(self, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | The element style. |

**Returns:** None

### setSize(int) {#setsize}

Number of rows or columns in a single band of striping. Applies only when type is firstRowStripe, secondRowStripe, firstColumnStripe, or secondColumnStripe.

```python
def setSize(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

