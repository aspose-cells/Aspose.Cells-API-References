---
title: "ThreadInterruptMonitor Class"
linktitle: "ThreadInterruptMonitor"
articleTitle: "ThreadInterruptMonitor"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ThreadInterruptMonitor class. Simple implementation of AbstractInterruptMonitor by starting another thread to require the interruption after ..."
type: docs
weight: 7560
url: "/python-java/asposecells.api/threadinterruptmonitor/"
keywords: "ThreadInterruptMonitor, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ThreadInterruptMonitor class

Simple implementation of [AbstractInterruptMonitor](../abstractinterruptmonitor/) by starting another thread to require the interruption after sleeping user specified limit.

```python
class ThreadInterruptMonitor : AbstractInterruptMonitor
```

## Constructors

| Name | Description |
| --- | --- |
| [ThreadInterruptMonitor](#constructor)(bool) | Initializes a new instance of the ThreadInterruptMonitor class. |

## Methods

| Name | Description |
| --- | --- |
| [finishMonitor](#finishmonitor)() | Finishes the monitor for one procedure. |
| [getTerminateWithoutException](#getterminatewithoutexception)() | See AbstractInterruptMonitor.getTerminateWithoutException(). This property is specified by user when constructing this monitor instance. |
| [isInterruptionRequested](#isinterruptionrequested)() | This implementation just checks whether the time cost(from the time when starting this monitor to now) is greater than user specified limit. |
| [startMonitor](#startmonitor)(int) | Starts the monitor with the specified time limit. The start time to calculate time cost is just when this method is called, so the procedure which needs to be monitored should be started just after this call. |

### ThreadInterruptMonitor(bool) {#constructor}

Initializes a new instance of the ThreadInterruptMonitor class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

### finishMonitor() {#finishmonitor}

Finishes the monitor for one procedure.

```python
def finishMonitor(self) -> None
```

**Returns:** None

### getTerminateWithoutException() {#getterminatewithoutexception}

See AbstractInterruptMonitor.getTerminateWithoutException(). This property is specified by user when constructing this monitor instance.

```python
def getTerminateWithoutException(self) -> bool
```

**Returns:** bool

### isInterruptionRequested() {#isinterruptionrequested}

This implementation just checks whether the time cost(from the time when starting this monitor to now) is greater than user specified limit.

```python
def isInterruptionRequested(self) -> bool
```

**Returns:** bool

### startMonitor(int) {#startmonitor}

Starts the monitor with the specified time limit. The start time to calculate time cost is just when this method is called, so the procedure which needs to be monitored should be started just after this call.

```python
def startMonitor(self, msLimit : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| msLimit | int | time limit(ms) to require the interruption. |

**Returns:** None

### See Also

* class [AbstractInterruptMonitor](../abstractinterruptmonitor/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

