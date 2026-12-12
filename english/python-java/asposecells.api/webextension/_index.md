---
title: "WebExtension Class"
linktitle: "WebExtension"
articleTitle: "WebExtension"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.WebExtension class. Represents an Office Add-in instance."
type: docs
weight: 8070
url: "/python-java/asposecells.api/webextension/"
keywords: "WebExtension, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## WebExtension class

Represents an Office Add-in instance.

```python
class WebExtension
```

## Methods

| Name | Description |
| --- | --- |
| [getAlterReferences](#getalterreferences)() | Gets a list of alter references. |
| [getBindings](#getbindings)() | Gets all bindings relationship between an Office Add-in and the data in the document. |
| [getId](#getid)() | Gets the uniquely identifies the Office Add-in instance in the current document. |
| [getProperties](#getproperties)() | Gets all properties of web extension. |
| [getReference](#getreference)() | Get the primary reference to an Office Add-in. |
| [isFrozen](#isfrozen)() | Indicates whether the user can interact with the Office Add-in or not. |
| [setFrozen](#setfrozen)(bool) | Indicates whether the user can interact with the Office Add-in or not. |
| [setId](#setid)(str) | Sets the uniquely identifies the Office Add-in instance in the current document. |

### getAlterReferences() {#getalterreferences}

Gets a list of alter references.

```python
def getAlterReferences(self) -> WebExtensionReferenceCollection
```

**Returns:** [WebExtensionReferenceCollection](../../../asposecells.api/webextensionreferencecollection/)

### getBindings() {#getbindings}

Gets all bindings relationship between an Office Add-in and the data in the document.

```python
def getBindings(self) -> WebExtensionBindingCollection
```

**Returns:** [WebExtensionBindingCollection](../../../asposecells.api/webextensionbindingcollection/)

### getId() {#getid}

Gets the uniquely identifies the Office Add-in instance in the current document.

```python
def getId(self) -> str
```

**Returns:** str

### getProperties() {#getproperties}

Gets all properties of web extension.

```python
def getProperties(self) -> WebExtensionPropertyCollection
```

**Returns:** [WebExtensionPropertyCollection](../../../asposecells.api/webextensionpropertycollection/)

### getReference() {#getreference}

Get the primary reference to an Office Add-in.

```python
def getReference(self) -> WebExtensionReference
```

**Returns:** [WebExtensionReference](../../../asposecells.api/webextensionreference/)

### isFrozen() {#isfrozen}

Indicates whether the user can interact with the Office Add-in or not.

```python
def isFrozen(self) -> bool
```

**Returns:** bool

### setFrozen(bool) {#setfrozen}

Indicates whether the user can interact with the Office Add-in or not.

```python
def setFrozen(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setId(str) {#setid}

Sets the uniquely identifies the Office Add-in instance in the current document.

```python
def setId(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

