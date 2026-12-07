---
title: "PageEndSavingArgs Class"
linktitle: "PageEndSavingArgs"
articleTitle: "PageEndSavingArgs"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PageEndSavingArgs class. Info for a page ends saving process."
type: docs
weight: 4620
url: "/python-java/asposecells.api/pageendsavingargs/"
keywords: "PageEndSavingArgs, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PageEndSavingArgs class

Info for a page ends saving process.

```python
class PageEndSavingArgs : PageSavingArgs
```

## Methods

| Name | Description |
| --- | --- |
| [getPageCount](../../asposecells.api/pagesavingargs/#getpagecount)() | Total page count. |
| [getPageIndex](../../asposecells.api/pagesavingargs/#getpageindex)() | Current page index, zero based. |
| [hasMorePages](#hasmorepages)() | Gets a value indicating whether having more pages to be output. The default value is true. |
| [setHasMorePages](#sethasmorepages)(bool) | Sets a value indicating whether having more pages to be output. The default value is true. |

### hasMorePages() {#hasmorepages}

Gets a value indicating whether having more pages to be output. The default value is true.

```python
def hasMorePages(self) -> bool
```

**Returns:** bool

### setHasMorePages(bool) {#sethasmorepages}

Sets a value indicating whether having more pages to be output. The default value is true.

```python
def setHasMorePages(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [PageSavingArgs](../pagesavingargs/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

