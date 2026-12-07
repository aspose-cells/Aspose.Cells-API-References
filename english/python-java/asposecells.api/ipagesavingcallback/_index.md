---
title: "IPageSavingCallback Class"
linktitle: "IPageSavingCallback"
articleTitle: "IPageSavingCallback"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.IPageSavingCallback class. Control/Indicate progress of page saving process."
type: docs
weight: 3470
url: "/python-java/asposecells.api/ipagesavingcallback/"
keywords: "IPageSavingCallback, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## IPageSavingCallback class

Control/Indicate progress of page saving process.

```python
class IPageSavingCallback
```

## Methods

| Name | Description |
| --- | --- |
| [pageEndSaving](#pageendsaving)(PageEndSavingArgs) | Control/Indicate a page ends to be output. |
| [pageStartSaving](#pagestartsaving)(PageStartSavingArgs) | Control/Indicate a page starts to be output. |

### pageEndSaving(PageEndSavingArgs) {#pageendsaving}

Control/Indicate a page ends to be output.

```python
def pageEndSaving(self, args : PageEndSavingArgs) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| args | PageEndSavingArgs | Info for a page ends saving process. |

**Returns:** None

### pageStartSaving(PageStartSavingArgs) {#pagestartsaving}

Control/Indicate a page starts to be output.

```python
def pageStartSaving(self, args : PageStartSavingArgs) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| args | PageStartSavingArgs | Info for a page starts saving process. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

