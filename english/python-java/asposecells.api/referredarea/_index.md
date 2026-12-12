---
title: "ReferredArea Class"
linktitle: "ReferredArea"
articleTitle: "ReferredArea"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ReferredArea class. Represents a referred area by the formula."
type: docs
weight: 5870
url: "/python-java/asposecells.api/referredarea/"
keywords: "ReferredArea, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ReferredArea class

Represents a referred area by the formula.

```python
class ReferredArea
```

## Methods

| Name | Description |
| --- | --- |
| [getEndColumn](#getendcolumn)() | The end column of the area. |
| [getEndRow](#getendrow)() | The end row of the area. |
| [getExternalFileName](#getexternalfilename)() | Get the external file name if this is an external reference. |
| [getSheetName](#getsheetname)() | Indicates which sheet this reference is in. |
| [getSheetNames](#getsheetnames)() | Names of all the worksheets this instance references to. |
| [getStartColumn](#getstartcolumn)() | The start column of the area. |
| [getStartRow](#getstartrow)() | The start row of the area. |
| [getValue](#getvalue)(int, int) | Gets cell value with given offset from the top-left of this area. |
| [getValue](#getvalue_1)(int, int, bool) | Gets cell value with given offset from the top-left of this area. |
| [getValues](#getvalues)() | Gets cell values in this area. |
| [getValues](#getvalues_1)(bool) | Gets cell values in this area. |
| [isArea](#isarea)() | Indicates whether this is an area. |
| [isEntireColumn](#isentirecolumn)() | Indicates whether this area contains all rows(entire column). |
| [isEntireRow](#isentirerow)() | Indicates whether this area contains all columns(entire row). |
| [isExternalLink](#isexternallink)() | Indicates whether this is an external link. |
| [toString](#tostring)() | Returns the reference address of this area. Generally it is the address of the reference which may be used in formula, such as "Sheet1!A1:C3". |

### getEndColumn() {#getendcolumn}

The end column of the area.

```python
def getEndColumn(self) -> int
```

**Returns:** int

### getEndRow() {#getendrow}

The end row of the area.

```python
def getEndRow(self) -> int
```

**Returns:** int

### getExternalFileName() {#getexternalfilename}

Get the external file name if this is an external reference.

```python
def getExternalFileName(self) -> str
```

**Returns:** str

### getSheetName() {#getsheetname}

Indicates which sheet this reference is in.

```python
def getSheetName(self) -> str
```

**Returns:** str

### getSheetNames() {#getsheetnames}

Names of all the worksheets this instance references to.

```python
def getSheetNames(self) -> list[str]
```

**Returns:** list[str]

### getStartColumn() {#getstartcolumn}

The start column of the area.

```python
def getStartColumn(self) -> int
```

**Returns:** int

### getStartRow() {#getstartrow}

The start row of the area.

```python
def getStartRow(self) -> int
```

**Returns:** int

### getValue(int, int) {#getvalue}

Gets cell value with given offset from the top-left of this area.

```python
def getValue(self, rowOffset : int, colOffset : int) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowOffset | int | row offset from the start row of this area |
| colOffset | int | column offset from the start row of this area |

**Returns:** "#REF!" if this area is invalid; "#N/A" if given offset out of this area; Otherwise return the cell value at given position.

### getValue(int, int, bool) {#getvalue_1}

Gets cell value with given offset from the top-left of this area.

```python
def getValue(self, rowOffset : int, colOffset : int, calculateFormulas : bool) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowOffset | int | row offset from the start row of this area |
| colOffset | int | column offset from the start row of this area |
| calculateFormulas | bool | Whether calculate it recursively if the specified reference is formula |

**Returns:** "#REF!" if this area is invalid; "#N/A" if given offset out of this area; Otherwise return the cell value at given position.

### getValues() {#getvalues}

Gets cell values in this area.

```python
def getValues(self) -> Any
```

**Returns:** Any

### getValues(bool) {#getvalues_1}

Gets cell values in this area.

```python
def getValues(self, calculateFormulas : bool) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| calculateFormulas | bool | In this range, if there are some formulas that have not been calculated, |

**Returns:** If this area is invalid, "#REF!" will be returned; If this area is one single cell, then return the cell value object; Otherwise return one 2D array for all values in this area.

### isArea() {#isarea}

Indicates whether this is an area.

```python
def isArea(self) -> bool
```

**Returns:** bool

### isEntireColumn() {#isentirecolumn}

Indicates whether this area contains all rows(entire column).

```python
def isEntireColumn(self) -> bool
```

**Returns:** bool

### isEntireRow() {#isentirerow}

Indicates whether this area contains all columns(entire row).

```python
def isEntireRow(self) -> bool
```

**Returns:** bool

### isExternalLink() {#isexternallink}

Indicates whether this is an external link.

```python
def isExternalLink(self) -> bool
```

**Returns:** bool

### toString() {#tostring}

Returns the reference address of this area. Generally it is the address of the reference which may be used in formula, such as "Sheet1!A1:C3".

```python
def toString(self) -> str
```

**Returns:** str

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

