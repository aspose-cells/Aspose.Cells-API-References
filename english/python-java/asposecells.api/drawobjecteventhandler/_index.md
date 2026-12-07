---
title: "DrawObjectEventHandler Class"
linktitle: "DrawObjectEventHandler"
articleTitle: "DrawObjectEventHandler"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DrawObjectEventHandler class. Interface to get DrawObject and Bound when rendering."
type: docs
weight: 2050
url: "/python-java/asposecells.api/drawobjecteventhandler/"
keywords: "DrawObjectEventHandler, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DrawObjectEventHandler class

Interface to get [DrawObject](../drawobject/) and Bound when rendering.

```python
class DrawObjectEventHandler
```

## Constructors

| Name | Description |
| --- | --- |
| [DrawObjectEventHandler](#constructor)() | Initializes a new instance of the DrawObjectEventHandler class. |

## Methods

| Name | Description |
| --- | --- |
| [draw](#draw)(DrawObject, float, float, float, float) | Implements this interface to get DrawObject and Bound when rendering. |

### DrawObjectEventHandler() {#constructor}

Initializes a new instance of the DrawObjectEventHandler class.

### draw(DrawObject, float, float, float, float) {#draw}

Implements this interface to get DrawObject and Bound when rendering.

```python
def draw(self, drawObject : DrawObject, x : float, y : float, width : float, height : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| drawObject | DrawObject | DrawObject will be initialized and returned when rendering |
| x | float | Left of DrawObject |
| y | float | Top of DrawObject |
| width | float | Width of DrawObject |
| height | float | Height of DrawObject |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

