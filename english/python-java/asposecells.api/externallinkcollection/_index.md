---
title: "ExternalLinkCollection Class"
linktitle: "ExternalLinkCollection"
articleTitle: "ExternalLinkCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ExternalLinkCollection class. Represents external links collection in a workbook."
type: docs
weight: 2440
url: "/python-java/asposecells.api/externallinkcollection/"
keywords: "ExternalLinkCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ExternalLinkCollection class

Represents external links collection in a workbook.

```python
class ExternalLinkCollection
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, list[str]) | Adds an external link. |
| [add](#add_1)(int, str, list[str]) | Add an external link . |
| [clear](#clear)() | Removes all external links. |
| [clear](#clear_1)(bool) | Removes all external links. |
| [get](#get)(int) | Gets the ExternalLink element at the specified index. |
| [getCount](#getcount)() | Gets the number of elements actually contained in the collection. |
| [iterator](#iterator)() | Get an enumerator that iterates through this collection. |
| [removeAt](#removeat)(int) | Removes the specified external link from the workbook. |
| [removeAt](#removeat_1)(int, bool) | Removes the specified external link from the workbook. |

### add(str, list[str]) {#add}

Adds an external link.

```python
def add(self, fileName : str, sheetNames : list[str]) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | str | The external file name. |
| sheetNames | list[str] | All sheet names of the external file. |

**Returns:** The position of the external name in this list.

### add(int, str, list[str]) {#add_1}

Add an external link .

```python
def add(self, directoryType : int, fileName : str, sheetNames : list[str]) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| directoryType | int | DirectoryType. The directory type of the file name. |
| fileName | str | the file name. |
| sheetNames | list[str] | All sheet names of the external file. |

**Returns:** The position of the external name in this list.

### clear() {#clear}

Removes all external links.

```python
def clear(self) -> None
```

**Returns:** None

### clear(bool) {#clear_1}

Removes all external links.

```python
def clear(self, updateReferencesAsLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| updateReferencesAsLocal | bool |  |

**Returns:** None

### get(int) {#get}

Gets the ExternalLink element at the specified index.

```python
def get(self, index : int) -> ExternalLink
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### getCount() {#getcount}

Gets the number of elements actually contained in the collection.

```python
def getCount(self) -> int
```

**Returns:** int

### iterator() {#iterator}

Get an enumerator that iterates through this collection.

```python
def iterator(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### removeAt(int) {#removeat}

Removes the specified external link from the workbook.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | the index of the external link to be removed. |

**Returns:** None

### removeAt(int, bool) {#removeat_1}

Removes the specified external link from the workbook.

```python
def removeAt(self, index : int, updateReferencesAsLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | the index of the external link to be removed. |
| updateReferencesAsLocal | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

