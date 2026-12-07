---
title: "DocumentPropertyCollection Class"
linktitle: "DocumentPropertyCollection"
articleTitle: "DocumentPropertyCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DocumentPropertyCollection class. Base class for BuiltInDocumentPropertyCollection and CustomDocumentPropertyCollection collections."
type: docs
weight: 2010
url: "/python-java/asposecells.api/documentpropertycollection/"
keywords: "DocumentPropertyCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DocumentPropertyCollection class

Base class for [BuiltInDocumentPropertyCollection](../builtindocumentpropertycollection/) and [CustomDocumentPropertyCollection](../customdocumentpropertycollection/) collections.

```python
class DocumentPropertyCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](#contains)(str) | Returns true if a property with the specified name exists in the collection. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(str) | Returns a DocumentProperty object by the name of the property. |
| [get](#get_1)(int) | Returns a DocumentProperty object by index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](#indexof)(str) | Gets the index of a property by name. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [remove](#remove)(str) | Removes a property with the specified name from the collection. |
| [removeAt](#removeat)(int) | Removes a property at the specified index. |

### contains(str) {#contains}

Returns true if a property with the specified name exists in the collection.

```python
def contains(self, name : str) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The case-insensitive name of the property. |

**Returns:** True if the property exists in the collection; false otherwise.

### get(str) {#get}

Returns a DocumentProperty object by the name of the property.

```python
def get(self, name : str) -> DocumentProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The case-insensitive name of the property to retrieve. |

**Returns:** [DocumentProperty](../../../asposecells.api/documentproperty/)

### get(int) {#get_1}

Returns a DocumentProperty object by index.

```python
def get(self, index : int) -> DocumentProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | Zero-based index of the DocumentProperty to retrieve. |

**Returns:** [DocumentProperty](../../../asposecells.api/documentproperty/)

### indexOf(str) {#indexof}

Gets the index of a property by name.

```python
def indexOf(self, name : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The case-insensitive name of the property. |

**Returns:** The zero based index. Negative value if not found.

### remove(str) {#remove}

Removes a property with the specified name from the collection.

```python
def remove(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The case-insensitive name of the property. |

**Returns:** None

### removeAt(int) {#removeat}

Removes a property at the specified index.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

