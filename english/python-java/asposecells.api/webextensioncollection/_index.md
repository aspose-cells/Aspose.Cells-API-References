---
title: "WebExtensionCollection Class"
linktitle: "WebExtensionCollection"
articleTitle: "WebExtensionCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.WebExtensionCollection class. Represents the list of web extension."
type: docs
weight: 8100
url: "/python-java/asposecells.api/webextensioncollection/"
keywords: "WebExtensionCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## WebExtensionCollection class

Represents the list of web extension.

```python
class WebExtensionCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)() | Adds a web extension. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addWebVideoPlayer](#addwebvideoplayer)(str, bool, int, int) | Add a web video player into exel. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets web extension by the specific index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) | Remove web extension by the index. |

### add() {#add}

Adds a web extension.

```python
def add(self) -> int
```

**Returns:** int

### addWebVideoPlayer(str, bool, int, int) {#addwebvideoplayer}

Add a web video player into exel.

```python
def addWebVideoPlayer(self, url : str, autoPlay : bool, startTime : int, endTime : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| url | str |  |
| autoPlay | bool | Indicates whether auto playing the video. |
| startTime | int | The start time in unit of seconds. |
| endTime | int | The end time in unit of seconds. |

**Returns:** int

### get(int) {#get}

Gets web extension by the specific index.

```python
def get(self, index : int) -> WebExtension
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** The web extension.

### removeAt(int) {#removeat}

Remove web extension by the index.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

