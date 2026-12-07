---
title: "SystemTimeInterruptMonitor Class"
linktitle: "SystemTimeInterruptMonitor"
articleTitle: "SystemTimeInterruptMonitor"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SystemTimeInterruptMonitor class. Simple implementation of AbstractInterruptMonitor by checking and comparing current system time with user s..."
type: docs
weight: 7140
url: "/python-java/asposecells.api/systemtimeinterruptmonitor/"
keywords: "SystemTimeInterruptMonitor, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SystemTimeInterruptMonitor class

Simple implementation of [AbstractInterruptMonitor](../abstractinterruptmonitor/) by checking and comparing current system time with user specified limit.

```python
class SystemTimeInterruptMonitor : AbstractInterruptMonitor
```

## Constructors

| Name | Description |
| --- | --- |
| [SystemTimeInterruptMonitor](#constructor)(bool) | Initializes a new instance of the SystemTimeInterruptMonitor class. |

## Methods

| Name | Description |
| --- | --- |
| [getTerminateWithoutException](#getterminatewithoutexception)() | See AbstractInterruptMonitor.getTerminateWithoutException(). This property is specified by user when constructing this monitor instance. |
| [isInterruptionRequested](#isinterruptionrequested)() | This implementation just checks whether the time cost(from the time when starting this monitor to now) is greater than user specified limit. |
| [startMonitor](#startmonitor)(int) | Starts the monitor with the specified time limit. The start time to calculate time cost is just when this method is called, so the procedure which needs to be monitored should be started just after this call. |

### SystemTimeInterruptMonitor(bool) {#constructor}

Initializes a new instance of the SystemTimeInterruptMonitor class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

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

