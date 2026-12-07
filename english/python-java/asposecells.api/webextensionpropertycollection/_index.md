---
title: "WebExtensionPropertyCollection Class"
linktitle: "WebExtensionPropertyCollection"
articleTitle: "WebExtensionPropertyCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.WebExtensionPropertyCollection class. Represents the list of web extension properties."
type: docs
weight: 8120
url: "/python-java/asposecells.api/webextensionpropertycollection/"
keywords: "WebExtensionPropertyCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## WebExtensionPropertyCollection class

Represents the list of web extension properties.

```python
class WebExtensionPropertyCollection : CollectionBase
```

## Constructors

| Name | Description |
| --- | --- |
| [WebExtensionPropertyCollection](#constructor)() | Initializes a new instance of the WebExtensionPropertyCollection class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, str) | Adds web extension property. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the property of web extension by the index. |
| [get](#get_1)(str) | Gets the property of web extension. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(str) | Remove the property by the name. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### WebExtensionPropertyCollection() {#constructor}

Initializes a new instance of the WebExtensionPropertyCollection class.

### add(str, str) {#add}

Adds web extension property.

```python
def add(self, name : str, value : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of property. |
| value | str | The value of property. |

**Returns:** The index of added property.

### get(int) {#get}

Gets the property of web extension by the index.

```python
def get(self, index : int) -> WebExtensionProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** The property of web extension.

### get(str) {#get_1}

Gets the property of web extension.

```python
def get(self, name : str) -> WebExtensionProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of property. |

**Returns:** The property of web extension.

### removeAt(str) {#removeat}

Remove the property by the name.

```python
def removeAt(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the property. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

