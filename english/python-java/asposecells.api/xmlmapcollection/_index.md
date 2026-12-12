---
title: "XmlMapCollection Class"
linktitle: "XmlMapCollection"
articleTitle: "XmlMapCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.XmlMapCollection class. A collection of XmlMap objects that represent XmlMap information."
type: docs
weight: 8360
url: "/python-java/asposecells.api/xmlmapcollection/"
keywords: "XmlMapCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## XmlMapCollection class

A collection of [XmlMap](../xmlmap/) objects that represent [XmlMap](../xmlmap/) information.

```python
class XmlMapCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str) | Add a XmlMap by the url/path of a xml/xsd file. The following code adds two XmlMaps by a xsd file and a xml file. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](#clear)() | Removes all XmlMaps. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the xml map by the specific index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(str) {#add}

Add a XmlMap by the url/path of a xml/xsd file. The following code adds two XmlMaps by a xsd file and a xml file.

```python
def add(self, url : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| url | str | url/path of a xml/xsd file. |

**Returns:** XmlMap object index.

### clear() {#clear}

Removes all XmlMaps.

```python
def clear(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the xml map by the specific index.

```python
def get(self, index : int) -> XmlMap
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** The xml map

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

