---
title: "ErrorCheckOption Class"
linktitle: "ErrorCheckOption"
articleTitle: "ErrorCheckOption"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ErrorCheckOption class. Error check setting applied on certain ranges."
type: docs
weight: 2320
url: "/python-java/asposecells.api/errorcheckoption/"
keywords: "ErrorCheckOption, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ErrorCheckOption class

Error check setting applied on certain ranges.

```python
class ErrorCheckOption
```

## Methods

| Name | Description |
| --- | --- |
| [addRange](#addrange)(CellArea) | Adds one influenced range by this setting. |
| [getCountOfRange](#getcountofrange)() | Gets the count of ranges that influenced by this setting. |
| [getRange](#getrange)(int) | Gets the influenced range of this setting by given index. |
| [isErrorCheck](#iserrorcheck)(int) | Checks whether given error type will be checked. |
| [removeRange](#removerange)(int) | Removes one range by given index. |
| [setErrorCheck](#seterrorcheck)(int, bool) | Sets whether given error type will be checked. |

### addRange(CellArea) {#addrange}

Adds one influenced range by this setting.

```python
def addRange(self, ca : CellArea) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | the range to be added. |

**Returns:** the index of the added range in the range list of this setting.

### getCountOfRange() {#getcountofrange}

Gets the count of ranges that influenced by this setting.

```python
def getCountOfRange(self) -> int
```

**Returns:** int

### getRange(int) {#getrange}

Gets the influenced range of this setting by given index.

```python
def getRange(self, index : int) -> CellArea
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | the index of range |

**Returns:** return influenced range at given index.

### isErrorCheck(int) {#iserrorcheck}

Checks whether given error type will be checked.

```python
def isErrorCheck(self, errorCheckType : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| errorCheckType | int | ErrorCheckType. error type can be checked |

**Returns:** return true if given error type will be checked(green triangle will be shown for cell if the check failed).

### removeRange(int) {#removerange}

Removes one range by given index.

```python
def removeRange(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | the index of the range to be removed. |

**Returns:** None

### setErrorCheck(int, bool) {#seterrorcheck}

Sets whether given error type will be checked.

```python
def setErrorCheck(self, errorCheckType : int, isCheck : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| errorCheckType | int | ErrorCheckType. error type can be checked. |
| isCheck | bool | true if given error type needs to be checked(green triangle will be shown for cell if the check failed). |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

