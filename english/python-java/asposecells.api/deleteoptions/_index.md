---
title: "DeleteOptions Class"
linktitle: "DeleteOptions"
articleTitle: "DeleteOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DeleteOptions class. Represents the setting of deleting rows/columns."
type: docs
weight: 1880
url: "/python-java/asposecells.api/deleteoptions/"
keywords: "DeleteOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DeleteOptions class

Represents the setting of deleting rows/columns.

```python
class DeleteOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [DeleteOptions](#constructor)() | Initializes a new instance of the DeleteOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getFormulaChangeMonitor](#getformulachangemonitor)() | Gets the monitor for tracking changes caused by the deletion. |
| [getUpdateReference](#getupdatereference)() | Indicates if update references in other worksheets. |
| [setFormulaChangeMonitor](#setformulachangemonitor)(AbstractFormulaChangeMonitor) | Sets the monitor for tracking changes caused by the deletion. |
| [setUpdateReference](#setupdatereference)(bool) | Indicates if update references in other worksheets. |

### DeleteOptions() {#constructor}

Initializes a new instance of the DeleteOptions class.

### getFormulaChangeMonitor() {#getformulachangemonitor}

Gets the monitor for tracking changes caused by the deletion.

```python
def getFormulaChangeMonitor(self) -> AbstractFormulaChangeMonitor
```

**Returns:** [AbstractFormulaChangeMonitor](../../../asposecells.api/abstractformulachangemonitor/)

### getUpdateReference() {#getupdatereference}

Indicates if update references in other worksheets.

```python
def getUpdateReference(self) -> bool
```

**Returns:** bool

### setFormulaChangeMonitor(AbstractFormulaChangeMonitor) {#setformulachangemonitor}

Sets the monitor for tracking changes caused by the deletion.

```python
def setFormulaChangeMonitor(self, value : AbstractFormulaChangeMonitor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AbstractFormulaChangeMonitor |  |

**Returns:** None

### setUpdateReference(bool) {#setupdatereference}

Indicates if update references in other worksheets.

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

