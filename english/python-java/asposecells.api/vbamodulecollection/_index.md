---
title: "VbaModuleCollection Class"
linktitle: "VbaModuleCollection"
articleTitle: "VbaModuleCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.VbaModuleCollection class. Represents the list of VbaModule"
type: docs
weight: 7930
url: "/python-java/asposecells.api/vbamodulecollection/"
keywords: "VbaModuleCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## VbaModuleCollection class

Represents the list of [VbaModule](../vbamodule/)

```python
class VbaModuleCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(Worksheet) | Adds module for a worksheet. |
| [add](#add_1)(int, str) | Adds module. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addDesignerStorage](#adddesignerstorage)(str, list[int]) |  |
| [addUserForm](#adduserform)(str, str, list[int]) | Inser user form into VBA Project. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets VbaModule in the list by the index. |
| [get](#get_1)(str) | Gets VbaModule in the list by the name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getDesignerStorage](#getdesignerstorage)(str) | Represents the data of Designer. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [remove](#remove)(Worksheet) | Removes module for a worksheet. |
| [remove](#remove_1)(str) | Remove the module by the name |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(Worksheet) {#add}

Adds module for a worksheet.

```python
def add(self, sheet : Worksheet) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheet | Worksheet | The worksheet |

**Returns:** int

### add(int, str) {#add_1}

Adds module.

```python
def add(self, type : int, name : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | VbaModuleType. The type of module. |
| name | str | The name of module. |

**Returns:** int

### addDesignerStorage(str, list[int]) {#adddesignerstorage}

```python
def addDesignerStorage(self, name : str, data : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str |  |
| data | list[int] |  |

**Returns:** None

### addUserForm(str, str, list[int]) {#adduserform}

Inser user form into VBA Project.

```python
def addUserForm(self, name : str, codes : str, designerStorage : list[int]) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of user form |
| codes | str | The codes for the user form |
| designerStorage | list[int] | the designer setting about the user form |

**Returns:** int

### get(int) {#get}

Gets VbaModule in the list by the index.

```python
def get(self, index : int) -> VbaModule
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** [VbaModule](../../../asposecells.api/vbamodule/)

### get(str) {#get_1}

Gets VbaModule in the list by the name.

```python
def get(self, name : str) -> VbaModule
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of module. |

**Returns:** [VbaModule](../../../asposecells.api/vbamodule/)

### getDesignerStorage(str) {#getdesignerstorage}

Represents the data of Designer.

```python
def getDesignerStorage(self, name : str) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str |  |

**Returns:** list[int]

### remove(Worksheet) {#remove}

Removes module for a worksheet.

```python
def remove(self, sheet : Worksheet) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheet | Worksheet | The worksheet |

**Returns:** None

### remove(str) {#remove_1}

Remove the module by the name

```python
def remove(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

