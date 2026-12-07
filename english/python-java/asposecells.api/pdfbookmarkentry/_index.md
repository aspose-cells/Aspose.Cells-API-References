---
title: "PdfBookmarkEntry Class"
linktitle: "PdfBookmarkEntry"
articleTitle: "PdfBookmarkEntry"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PdfBookmarkEntry class. PdfBookmarkEntry is an entry in pdf bookmark. if Text property of current instance is null or \"\", current instance wi..."
type: docs
weight: 4780
url: "/python-java/asposecells.api/pdfbookmarkentry/"
keywords: "PdfBookmarkEntry, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PdfBookmarkEntry class

PdfBookmarkEntry is an entry in pdf bookmark. if Text property of current instance is null or "", current instance will be hidden and children will be inserted on current level.

```python
class PdfBookmarkEntry
```

## Constructors

| Name | Description |
| --- | --- |
| [PdfBookmarkEntry](#constructor)() | Initializes a new instance of the PdfBookmarkEntry class. |

## Methods

| Name | Description |
| --- | --- |
| [getDestination](#getdestination)() | The cell to which the bookmark link. |
| [getDestinationName](#getdestinationname)() | Gets name of destination. |
| [getSubEntry](#getsubentry)() | SubEntry of a bookmark. |
| [getText](#gettext)() | Title of a bookmark. |
| [isCollapse](#iscollapse)() | When this property is true, the bookmarkentry will collapse, otherwise it will expand. |
| [isOpen](#isopen)() | When this property is true, the bookmarkentry will expand, otherwise it will collapse. |
| [setCollapse](#setcollapse)(bool) | When this property is true, the bookmarkentry will collapse, otherwise it will expand. |
| [setDestination](#setdestination)(Cell) | The cell to which the bookmark link. |
| [setDestinationName](#setdestinationname)(str) | Sets name of destination. |
| [setOpen](#setopen)(bool) | When this property is true, the bookmarkentry will expand, otherwise it will collapse. |
| [setSubEntry](#setsubentry)(list[Any]) | SubEntry of a bookmark. |
| [setText](#settext)(str) | Title of a bookmark. |

### PdfBookmarkEntry() {#constructor}

Initializes a new instance of the PdfBookmarkEntry class.

### getDestination() {#getdestination}

The cell to which the bookmark link.

```python
def getDestination(self) -> Cell
```

**Returns:** [Cell](../../../asposecells.api/cell/)

### getDestinationName() {#getdestinationname}

Gets name of destination.

```python
def getDestinationName(self) -> str
```

**Returns:** str

### getSubEntry() {#getsubentry}

SubEntry of a bookmark.

```python
def getSubEntry(self) -> list[Any]
```

**Returns:** list[Any]

### getText() {#gettext}

Title of a bookmark.

```python
def getText(self) -> str
```

**Returns:** str

### isCollapse() {#iscollapse}

When this property is true, the bookmarkentry will collapse, otherwise it will expand.

```python
def isCollapse(self) -> bool
```

**Returns:** bool

### isOpen() {#isopen}

When this property is true, the bookmarkentry will expand, otherwise it will collapse.

```python
def isOpen(self) -> bool
```

**Returns:** bool

### setCollapse(bool) {#setcollapse}

When this property is true, the bookmarkentry will collapse, otherwise it will expand.

```python
def setCollapse(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDestination(Cell) {#setdestination}

The cell to which the bookmark link.

```python
def setDestination(self, value : Cell) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Cell |  |

**Returns:** None

### setDestinationName(str) {#setdestinationname}

Sets name of destination.

```python
def setDestinationName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setOpen(bool) {#setopen}

When this property is true, the bookmarkentry will expand, otherwise it will collapse.

```python
def setOpen(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSubEntry(list[Any]) {#setsubentry}

SubEntry of a bookmark.

```python
def setSubEntry(self, value : list[Any]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[Any] |  |

**Returns:** None

### setText(str) {#settext}

Title of a bookmark.

```python
def setText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

