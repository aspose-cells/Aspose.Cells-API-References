---
title: "WebExtensionReference Class"
linktitle: "WebExtensionReference"
articleTitle: "WebExtensionReference"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.WebExtensionReference class. Represents identify the provider location and version of the extension."
type: docs
weight: 8130
url: "/python-java/asposecells.api/webextensionreference/"
keywords: "WebExtensionReference, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## WebExtensionReference class

Represents identify the provider location and version of the extension.

```python
class WebExtensionReference
```

## Methods

| Name | Description |
| --- | --- |
| [getId](#getid)() | Gets the identifier associated with the Office Add-in within a catalog provider. The identifier MUST be unique within a catalog provider. |
| [getStoreName](#getstorename)() | Gets the instance of the marketplace where the Office Add-in is stored. . |
| [getStoreType](#getstoretype)() | Gets the type of marketplace that the store attribute identifies. See WebExtensionStoreType |
| [getVersion](#getversion)() | Gets the version. |
| [setId](#setid)(str) | Sets the identifier associated with the Office Add-in within a catalog provider. The identifier MUST be unique within a catalog provider. |
| [setStoreName](#setstorename)(str) | Sets the instance of the marketplace where the Office Add-in is stored. . |
| [setStoreType](#setstoretype)(int) | Sets the type of marketplace that the store attribute identifies. See WebExtensionStoreType |
| [setVersion](#setversion)(str) | Sets the version. |

### getId() {#getid}

Gets the identifier associated with the Office Add-in within a catalog provider. The identifier MUST be unique within a catalog provider.

```python
def getId(self) -> str
```

**Returns:** str

### getStoreName() {#getstorename}

Gets the instance of the marketplace where the Office Add-in is stored. .

```python
def getStoreName(self) -> str
```

**Returns:** str

### getStoreType() {#getstoretype}

Gets the type of marketplace that the store attribute identifies. See WebExtensionStoreType

```python
def getStoreType(self) -> int
```

**Returns:** int

### getVersion() {#getversion}

Gets the version.

```python
def getVersion(self) -> str
```

**Returns:** str

### setId(str) {#setid}

Sets the identifier associated with the Office Add-in within a catalog provider. The identifier MUST be unique within a catalog provider.

```python
def setId(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setStoreName(str) {#setstorename}

Sets the instance of the marketplace where the Office Add-in is stored. .

```python
def setStoreName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setStoreType(int) {#setstoretype}

Sets the type of marketplace that the store attribute identifies. See WebExtensionStoreType

```python
def setStoreType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setVersion(str) {#setversion}

Sets the version.

```python
def setVersion(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

