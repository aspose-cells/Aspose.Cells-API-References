---
title: "RevisionLogCollection Class"
linktitle: "RevisionLogCollection"
articleTitle: "RevisionLogCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RevisionLogCollection class. Represents all revision logs."
type: docs
weight: 6110
url: "/python-java/asposecells.api/revisionlogcollection/"
keywords: "RevisionLogCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RevisionLogCollection class

Represents all revision logs.

```python
class RevisionLogCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets RevisionLog by index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getDaysPreservingHistory](#getdayspreservinghistory)() | Gets the number of days the spreadsheet application will keep the change history for this workbook. |
| [highlightChanges](#highlightchanges)(HighlightChangesOptions) | Highlights changes of shared workbook. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [setDaysPreservingHistory](#setdayspreservinghistory)(int) | Sets the number of days the spreadsheet application will keep the change history for this workbook. |

### get(int) {#get}

Gets RevisionLog by index.

```python
def get(self, index : int) -> RevisionLog
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** Returns RevisionLog object.

### getDaysPreservingHistory() {#getdayspreservinghistory}

Gets the number of days the spreadsheet application will keep the change history for this workbook.

```python
def getDaysPreservingHistory(self) -> int
```

**Returns:** int

### highlightChanges(HighlightChangesOptions) {#highlightchanges}

Highlights changes of shared workbook.

```python
def highlightChanges(self, options : HighlightChangesOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | HighlightChangesOptions | Set the options for filtering which changes should be tracked. |

**Returns:** None

### setDaysPreservingHistory(int) {#setdayspreservinghistory}

Sets the number of days the spreadsheet application will keep the change history for this workbook.

```python
def setDaysPreservingHistory(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

