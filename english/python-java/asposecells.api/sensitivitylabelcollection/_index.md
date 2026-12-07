---
title: "SensitivityLabelCollection Class"
linktitle: "SensitivityLabelCollection"
articleTitle: "SensitivityLabelCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SensitivityLabelCollection class. Represents the list of sensitivity labels."
type: docs
weight: 6300
url: "/python-java/asposecells.api/sensitivitylabelcollection/"
keywords: "SensitivityLabelCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SensitivityLabelCollection class

Represents the list of sensitivity labels.

```python
class SensitivityLabelCollection : CollectionBase
```

## Constructors

| Name | Description |
| --- | --- |
| [SensitivityLabelCollection](#constructor)() | Initializes a new instance of the SensitivityLabelCollection class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, bool, int, str, int) | Adds a sensitivity label. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](../../asposecells.api/collectionbase/#get)(int) | Get an item at specified position. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### SensitivityLabelCollection() {#constructor}

Initializes a new instance of the SensitivityLabelCollection class.

### add(str, bool, int, str, int) {#add}

Adds a sensitivity label.

```python
def add(self, id : str, isEnabled : bool, methodType : int, siteId : str, markType : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| id | str | The id of the label. |
| isEnabled | bool | Indicates whether this sensitivity label is enabled. |
| methodType | int | SensitivityLabelAssignmentType. The assignment method type. |
| siteId | str | The id of the site. |
| markType | int | SensitivityLabelMarkType. The mark type. |

**Returns:** int

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

