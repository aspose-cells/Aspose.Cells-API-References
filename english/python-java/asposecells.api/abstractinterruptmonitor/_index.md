---
title: "AbstractInterruptMonitor Class"
linktitle: "AbstractInterruptMonitor"
articleTitle: "AbstractInterruptMonitor"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AbstractInterruptMonitor class. Monitor for interruption requests in all time-consuming operations."
type: docs
weight: 70
url: "/python-java/asposecells.api/abstractinterruptmonitor/"
keywords: "AbstractInterruptMonitor, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AbstractInterruptMonitor class

Monitor for interruption requests in all time-consuming operations.

```python
class AbstractInterruptMonitor
```

## Constructors

| Name | Description |
| --- | --- |
| [AbstractInterruptMonitor](#constructor)() | Initializes a new instance of the AbstractInterruptMonitor class. |

## Methods

| Name | Description |
| --- | --- |
| [getTerminateWithoutException](#getterminatewithoutexception)() | When procedure is interrupted, whether terminate the procedure quietly or throw an Exception. Default is false, that is, when AbstractInterruptMonitor.isInterruptionRequested() is true, a CellsException with code ExceptionType.INTERRUPTED will be thrown. |
| [isInterruptionRequested](#isinterruptionrequested)() | Indicates whether interruption is requested for current operation. If true then current operation will be interrupted. Implementation should perform fast and efficient check here, otherwise it may become another bottleneck for the procedure. |

### AbstractInterruptMonitor() {#constructor}

Initializes a new instance of the AbstractInterruptMonitor class.

### getTerminateWithoutException() {#getterminatewithoutexception}

When procedure is interrupted, whether terminate the procedure quietly or throw an Exception. Default is false, that is, when AbstractInterruptMonitor.isInterruptionRequested() is true, a CellsException with code ExceptionType.INTERRUPTED will be thrown.

```python
def getTerminateWithoutException(self) -> bool
```

**Returns:** bool

### isInterruptionRequested() {#isinterruptionrequested}

Indicates whether interruption is requested for current operation. If true then current operation will be interrupted. Implementation should perform fast and efficient check here, otherwise it may become another bottleneck for the procedure.

```python
def isInterruptionRequested(self) -> bool
```

**Returns:** bool

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

