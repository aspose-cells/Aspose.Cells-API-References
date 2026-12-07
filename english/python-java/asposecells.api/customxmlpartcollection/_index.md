---
title: "CustomXmlPartCollection Class"
linktitle: "CustomXmlPartCollection"
articleTitle: "CustomXmlPartCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CustomXmlPartCollection class. Represents a Custom XML Data Storage Part (custom XML data within a package)."
type: docs
weight: 1570
url: "/python-java/asposecells.api/customxmlpartcollection/"
keywords: "CustomXmlPartCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CustomXmlPartCollection class

Represents a Custom XML Data Storage Part (custom XML data within a package).

```python
class CustomXmlPartCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(list[int], list[int]) | Adds an item to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets an item at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [selectByID](#selectbyid)(str) | Gets an item by id. |

### add(list[int], list[int]) {#add}

Adds an item to the collection.

```python
def add(self, data : list[int], schemaData : list[int]) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | list[int] | The XML content of this Custom XML Data Storage Part. |
| schemaData | list[int] | The set of XML schemas that are associated with this custom XML part. |

**Returns:** int

### get(int) {#get}

Gets an item at the specified index.

```python
def get(self, index : int) -> CustomXmlPart
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** [CustomXmlPart](../../../asposecells.api/customxmlpart/)

### selectByID(str) {#selectbyid}

Gets an item by id.

```python
def selectByID(self, id : str) -> CustomXmlPart
```

| Parameter | Type | Description |
| --- | --- | --- |
| id | str | Contains the GUID for the custom XML part. |

**Returns:** [CustomXmlPart](../../../asposecells.api/customxmlpart/)

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

