---
title: "ExternalConnectionCollection Class"
linktitle: "ExternalConnectionCollection"
articleTitle: "ExternalConnectionCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ExternalConnectionCollection class. Specifies the ExternalConnection collection"
type: docs
weight: 2420
url: "/python-java/asposecells.api/externalconnectioncollection/"
keywords: "ExternalConnectionCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ExternalConnectionCollection class

Specifies the [ExternalConnection](../externalconnection/) collection

```python
class ExternalConnectionCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the ExternalConnection element at the specified index. |
| [get](#get_1)(str) | Gets the ExternalConnection element with the specified name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getExternalConnectionById](#getexternalconnectionbyid)(int) | Gets the ExternalConnection element with the specified id. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### get(int) {#get}

Gets the ExternalConnection element at the specified index.

```python
def get(self, index : int) -> ExternalConnection
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### get(str) {#get_1}

Gets the ExternalConnection element with the specified name.

```python
def get(self, connectionName : str) -> ExternalConnection
```

| Parameter | Type | Description |
| --- | --- | --- |
| connectionName | str | the name of data connection |

**Returns:** The element with the specified name.

### getExternalConnectionById(int) {#getexternalconnectionbyid}

Gets the ExternalConnection element with the specified id.

```python
def getExternalConnectionById(self, connId : int) -> ExternalConnection
```

| Parameter | Type | Description |
| --- | --- | --- |
| connId | int | external connection id |

**Returns:** The element with the specified id.

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

