---
title: "InsertOptions Class"
linktitle: "InsertOptions"
articleTitle: "InsertOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.InsertOptions class. Represents the options of inserting."
type: docs
weight: 3450
url: "/python-java/asposecells.api/insertoptions/"
keywords: "InsertOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## InsertOptions class

Represents the options of inserting.

```python
class InsertOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [InsertOptions](#constructor)() | Initializes a new instance of the InsertOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getCopyFormatType](#getcopyformattype)() | See CopyFormatType |
| [getFormulaChangeMonitor](#getformulachangemonitor)() | Gets the monitor for tracking changes caused by the insertion. |
| [getUpdateReference](#getupdatereference)() | Indicates if references in other worksheets will be updated. |
| [setCopyFormatType](#setcopyformattype)(int) | See CopyFormatType |
| [setFormulaChangeMonitor](#setformulachangemonitor)(AbstractFormulaChangeMonitor) | Sets the monitor for tracking changes caused by the insertion. |
| [setUpdateReference](#setupdatereference)(bool) | Indicates if references in other worksheets will be updated. |

### InsertOptions() {#constructor}

Initializes a new instance of the InsertOptions class.

### getCopyFormatType() {#getcopyformattype}

See CopyFormatType

```python
def getCopyFormatType(self) -> int
```

**Returns:** int

### getFormulaChangeMonitor() {#getformulachangemonitor}

Gets the monitor for tracking changes caused by the insertion.

```python
def getFormulaChangeMonitor(self) -> AbstractFormulaChangeMonitor
```

**Returns:** [AbstractFormulaChangeMonitor](../../../asposecells.api/abstractformulachangemonitor/)

### getUpdateReference() {#getupdatereference}

Indicates if references in other worksheets will be updated.

```python
def getUpdateReference(self) -> bool
```

**Returns:** bool

### setCopyFormatType(int) {#setcopyformattype}

See CopyFormatType

```python
def setCopyFormatType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setFormulaChangeMonitor(AbstractFormulaChangeMonitor) {#setformulachangemonitor}

Sets the monitor for tracking changes caused by the insertion.

```python
def setFormulaChangeMonitor(self, value : AbstractFormulaChangeMonitor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AbstractFormulaChangeMonitor |  |

**Returns:** None

### setUpdateReference(bool) {#setupdatereference}

Indicates if references in other worksheets will be updated.

```python
def setUpdateReference(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

