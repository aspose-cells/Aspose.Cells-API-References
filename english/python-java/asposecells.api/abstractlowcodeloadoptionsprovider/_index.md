---
title: "AbstractLowCodeLoadOptionsProvider Class"
linktitle: "AbstractLowCodeLoadOptionsProvider"
articleTitle: "AbstractLowCodeLoadOptionsProvider"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AbstractLowCodeLoadOptionsProvider class. Implementation to provide multiple load options for processes that use multiple inputs(such as temp..."
type: docs
weight: 80
url: "/python-java/asposecells.api/abstractlowcodeloadoptionsprovider/"
keywords: "AbstractLowCodeLoadOptionsProvider, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AbstractLowCodeLoadOptionsProvider class

Implementation to provide multiple load options for processes that use multiple inputs(such as template files).

```python
class AbstractLowCodeLoadOptionsProvider
```

## Constructors

| Name | Description |
| --- | --- |
| [AbstractLowCodeLoadOptionsProvider](#constructor)() | Initializes a new instance of the AbstractLowCodeLoadOptionsProvider class. |

## Methods

| Name | Description |
| --- | --- |
| [finish](#finish)(LowCodeLoadOptions) | Releases resources after processing currently part of input. |
| [getCurrent](#getcurrent)() | Gets the load options from which to load data of currently processed part. |
| [moveNext](#movenext)() | Checks whether there is more input. |

### AbstractLowCodeLoadOptionsProvider() {#constructor}

Initializes a new instance of the AbstractLowCodeLoadOptionsProvider class.

### finish(LowCodeLoadOptions) {#finish}

Releases resources after processing currently part of input.

```python
def finish(self, part : LowCodeLoadOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| part | LowCodeLoadOptions | the load options used for currently split part. |

**Returns:** None

### getCurrent() {#getcurrent}

Gets the load options from which to load data of currently processed part.

```python
def getCurrent(self) -> LowCodeLoadOptions
```

**Returns:** [LowCodeLoadOptions](../../../asposecells.api/lowcodeloadoptions/)

### moveNext() {#movenext}

Checks whether there is more input.

```python
def moveNext(self) -> bool
```

**Returns:** bool

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

