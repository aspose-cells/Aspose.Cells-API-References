---
title: "PictureCollection Class"
linktitle: "PictureCollection"
articleTitle: "PictureCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PictureCollection class. Encapsulates a collection of Picture objects."
type: docs
weight: 4910
url: "/python-java/asposecells.api/picturecollection/"
keywords: "PictureCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PictureCollection class

Encapsulates a collection of [Picture](../picture/) objects.

```python
class PictureCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int, int, int, InputStream) | Adds a picture to the collection. |
| [add](#add_1)(int, int, int, int, str) | Adds a picture to the collection. |
| [add](#add_2)(int, int, InputStream) | Adds a picture to the collection. |
| [add](#add_3)(int, int, str) | Adds a picture to the collection. |
| [add](#add_4)(int, int, InputStream, int, int) | Adds a picture to the collection. |
| [add](#add_5)(int, int, str, int, int) | Adds a picture to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [camera](#camera)(int, int, str) | Takes a photo of the range. |
| [clear](#clear)() | Clear all pictures. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the Picture element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) | Remove shapes at the specific index |

### add(int, int, int, int, InputStream) {#add}

Adds a picture to the collection.

```python
def add(self, topRow : int, leftColumn : int, bottomRow : int, rightColumn : int, stream : InputStream) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| bottomRow | int | Lower right row index |
| rightColumn | int | Lower right column index |
| stream | InputStream | Stream object which contains the image data. |

**Returns:** Picture object index.

### add(int, int, int, int, str) {#add_1}

Adds a picture to the collection.

```python
def add(self, topRow : int, leftColumn : int, bottomRow : int, rightColumn : int, fileName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| bottomRow | int | Lower right row index |
| rightColumn | int | Lower right column index |
| fileName | str | Image filename. |

**Returns:** Picture object index.

### add(int, int, InputStream) {#add_2}

Adds a picture to the collection.

```python
def add(self, topRow : int, leftColumn : int, stream : InputStream) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| stream | InputStream | Stream object which contains the image data. |

**Returns:** Picture object index.

### add(int, int, str) {#add_3}

Adds a picture to the collection.

```python
def add(self, topRow : int, leftColumn : int, fileName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| fileName | str | Image filename. |

**Returns:** Picture object index.

### add(int, int, InputStream, int, int) {#add_4}

Adds a picture to the collection.

```python
def add(self, topRow : int, leftColumn : int, stream : InputStream, widthScale : int, heightScale : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| stream | InputStream | Stream object which contains the image data. |
| widthScale | int | Scale of image width, a percentage. |
| heightScale | int | Scale of image height, a percentage. |

**Returns:** Picture object index.

### add(int, int, str, int, int) {#add_5}

Adds a picture to the collection.

```python
def add(self, topRow : int, leftColumn : int, fileName : str, widthScale : int, heightScale : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| fileName | str | Image filename. |
| widthScale | int | Scale of image width, a percentage. |
| heightScale | int | Scale of image height, a percentage. |

**Returns:** Picture object index.

### camera(int, int, str) {#camera}

Takes a photo of the range.

```python
def camera(self, row : int, column : int, range : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index of this picture. |
| column | int | The column index of this picture. |
| range | str | The area that requires photography |

**Returns:** int

### clear() {#clear}

Clear all pictures.

```python
def clear(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the Picture element at the specified index.

```python
def get(self, index : int) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### removeAt(int) {#removeat}

Remove shapes at the specific index

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

