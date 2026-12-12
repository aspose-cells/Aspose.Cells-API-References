---
title: "SmartTag Class"
linktitle: "SmartTag"
articleTitle: "SmartTag"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SmartTag class. Represents a smart tag."
type: docs
weight: 6760
url: "/python-java/asposecells.api/smarttag/"
keywords: "SmartTag, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SmartTag class

Represents a smart tag.

```python
class SmartTag
```

## Methods

| Name | Description |
| --- | --- |
| [getDeleted](#getdeleted)() | Indicates whether the smart tag is deleted. |
| [getName](#getname)() | Gets the name of the smart tag. |
| [getProperties](#getproperties)() | Gets the properties of the smart tag. |
| [getUri](#geturi)() | Gets the namespace URI of the smart tag. |
| [setDeleted](#setdeleted)(bool) | Indicates whether the smart tag is deleted. |
| [setLink](#setlink)(str, str) | Change the name and the namespace URI of the smart tag. |
| [setProperties](#setproperties)(SmartTagPropertyCollection) | Sets the properties of the smart tag. |

### getDeleted() {#getdeleted}

Indicates whether the smart tag is deleted.

```python
def getDeleted(self) -> bool
```

**Returns:** bool

### getName() {#getname}

Gets the name of the smart tag.

```python
def getName(self) -> str
```

**Returns:** str

### getProperties() {#getproperties}

Gets the properties of the smart tag.

```python
def getProperties(self) -> SmartTagPropertyCollection
```

**Returns:** [SmartTagPropertyCollection](../../../asposecells.api/smarttagpropertycollection/)

### getUri() {#geturi}

Gets the namespace URI of the smart tag.

```python
def getUri(self) -> str
```

**Returns:** str

### setDeleted(bool) {#setdeleted}

Indicates whether the smart tag is deleted.

```python
def setDeleted(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLink(str, str) {#setlink}

Change the name and  the namespace URI of the smart tag.

```python
def setLink(self, uri : str, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| uri | str | The namespace URI of the smart tag. |
| name | str | The name of the smart tag. |

**Returns:** None

### setProperties(SmartTagPropertyCollection) {#setproperties}

Sets the properties of the smart tag.

```python
def setProperties(self, value : SmartTagPropertyCollection) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SmartTagPropertyCollection |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

