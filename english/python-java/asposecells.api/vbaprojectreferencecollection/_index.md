---
title: "VbaProjectReferenceCollection Class"
linktitle: "VbaProjectReferenceCollection"
articleTitle: "VbaProjectReferenceCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.VbaProjectReferenceCollection class. Represents all references of VBA project."
type: docs
weight: 7970
url: "/python-java/asposecells.api/vbaprojectreferencecollection/"
keywords: "VbaProjectReferenceCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## VbaProjectReferenceCollection class

Represents all references of VBA project.

```python
class VbaProjectReferenceCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addControlReferernce](#addcontrolreferernce)(str, str, str, str) | Add a reference to a twiddled type library and its extended type library. |
| [addControlRefrernce](#addcontrolrefrernce)(str, str, str, str) | :deprecated: Use VbaProjectReferenceCollection.AddControlReferernce() method instead. |
| [addProjectReferernce](#addprojectreferernce)(str, str, str) | Adds a reference to an external VBA project. |
| [addProjectRefrernce](#addprojectrefrernce)(str, str, str) | :deprecated: Use VbaProjectReferenceCollection.AddProjectReferernce() method instead. |
| [addRegisteredReference](#addregisteredreference)(str, str) | Add a reference to an Automation type library. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [copy](#copy)(VbaProjectReferenceCollection) | Copies references from other VBA project. |
| [get](#get)(int) | Get the reference in the list by the index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### addControlReferernce(str, str, str, str) {#addcontrolreferernce}

Add a reference to a twiddled type library and its extended type library.

```python
def addControlReferernce(self, name : str, libid : str, twiddledlibid : str, extendedLibid : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of reference. |
| libid | str | The identifier of an Automation type library. |
| twiddledlibid | str | The identifier of a twiddled type library |
| extendedLibid | str | The identifier of an extended type library |

**Returns:** int

### addControlRefrernce(str, str, str, str) {#addcontrolrefrernce}

:deprecated: Use VbaProjectReferenceCollection.AddControlReferernce() method instead.

```python
def addControlRefrernce(self, name : str, libid : str, twiddledlibid : str, extendedLibid : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str |  |
| libid | str |  |
| twiddledlibid | str |  |
| extendedLibid | str |  |

**Returns:** int

### addProjectReferernce(str, str, str) {#addprojectreferernce}

Adds a reference to an external VBA project.

```python
def addProjectReferernce(self, name : str, absoluteLibid : str, relativeLibid : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of reference. |
| absoluteLibid | str | The referenced VBA project's identifier with an absolute path. |
| relativeLibid | str | The referenced VBA project's identifier with an relative path. |

**Returns:** int

### addProjectRefrernce(str, str, str) {#addprojectrefrernce}

:deprecated: Use VbaProjectReferenceCollection.AddProjectReferernce() method instead.

```python
def addProjectRefrernce(self, name : str, absoluteLibid : str, relativeLibid : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str |  |
| absoluteLibid | str |  |
| relativeLibid | str |  |

**Returns:** int

### addRegisteredReference(str, str) {#addregisteredreference}

Add a reference to an Automation type library.

```python
def addRegisteredReference(self, name : str, libid : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of reference. |
| libid | str | The identifier of an Automation type library. |

**Returns:** int

### copy(VbaProjectReferenceCollection) {#copy}

Copies references from other VBA project.

```python
def copy(self, source : VbaProjectReferenceCollection) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | VbaProjectReferenceCollection | The source references. |

**Returns:** None

### get(int) {#get}

Get the reference in the list by the index.

```python
def get(self, i : int) -> VbaProjectReference
```

| Parameter | Type | Description |
| --- | --- | --- |
| i | int | The index. |

**Returns:** [VbaProjectReference](../../../asposecells.api/vbaprojectreference/)

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

