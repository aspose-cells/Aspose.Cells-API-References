---
title: "InterruptMonitor Class"
linktitle: "InterruptMonitor"
articleTitle: "InterruptMonitor"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.InterruptMonitor class. Represents all operator about the interrupt."
type: docs
weight: 3460
url: "/python-java/asposecells.api/interruptmonitor/"
keywords: "InterruptMonitor, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## InterruptMonitor class

Represents all operator about the interrupt.

```python
class InterruptMonitor : AbstractInterruptMonitor
```

## Constructors

| Name | Description |
| --- | --- |
| [InterruptMonitor](#constructor)() | Initializes a new instance of the InterruptMonitor class. |

## Methods

| Name | Description |
| --- | --- |
| [getTerminateWithoutException](../../asposecells.api/abstractinterruptmonitor/#getterminatewithoutexception)() | When procedure is interrupted, whether terminate the procedure quietly or throw an Exception. Default is false, that is, when AbstractInterruptMonitor.isInterruptionRequested() is true, a CellsException with code ExceptionType.INTERRUPTED will be thrown. |
| [interrupt](#interrupt)() | Interrupt the current operator. |
| [isInterruptionRequested](#isinterruptionrequested)() | Mark the monitor as requesting interruption |

### InterruptMonitor() {#constructor}

Initializes a new instance of the InterruptMonitor class.

### interrupt() {#interrupt}

Interrupt the current operator.

```python
def interrupt(self) -> None
```

**Returns:** None

### isInterruptionRequested() {#isinterruptionrequested}

Mark the monitor as requesting interruption

```python
def isInterruptionRequested(self) -> bool
```

**Returns:** bool

### See Also

* class [AbstractInterruptMonitor](../abstractinterruptmonitor/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

