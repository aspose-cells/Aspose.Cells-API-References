---
title: "FontConfigs Class"
linktitle: "FontConfigs"
articleTitle: "FontConfigs"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FontConfigs class. Specifies font settings"
type: docs
weight: 2670
url: "/python-java/asposecells.api/fontconfigs/"
keywords: "FontConfigs, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FontConfigs class

Specifies font settings

```python
class FontConfigs
```

## Constructors

| Name | Description |
| --- | --- |
| [FontConfigs](#constructor)() | Initializes a new instance of the FontConfigs class. |

## Methods

| Name | Description |
| --- | --- |
| [getDefaultFontName](#getdefaultfontname)() | Gets the default font name. |
| [getFontFileDataInfo](#getfontfiledatainfo)(str, bool, bool, bool) | Get data information of font file data. |
| [getFontSources](#getfontsources)() | Gets a copy of the array that contains the list of sources |
| [getFontSubstitutes](#getfontsubstitutes)(str) | Returns an array containing font substitute names to be used if original font is not present. |
| [isFontAvailable](#isfontavailable)(str) | Indicate whether the font is available. |
| [setDefaultFontName](#setdefaultfontname)(str) | Sets the default font name. |
| [setFontExclusiveSources](#setfontexclusivesources)(list[FontSourceBase]) | Sets the fonts exclusive sources. Only fonts in the sources will be used. |
| [setFontFolder](#setfontfolder)(str, bool) | Sets the fonts folder |
| [setFontFolders](#setfontfolders)(list[str], bool) | Sets the fonts folder |
| [setFontSources](#setfontsources)(list[FontSourceBase]) | Sets the font sources. |
| [setFontSubstitutes](#setfontsubstitutes)(str, list[str]) | Font substitute names for given original font name. |

### FontConfigs() {#constructor}

Initializes a new instance of the FontConfigs class.

### getDefaultFontName() {#getdefaultfontname}

Gets the default font name.

```python
def getDefaultFontName(self) -> str
```

**Returns:** str

### getFontFileDataInfo(str, bool, bool, bool) {#getfontfiledatainfo}

Get data information of font file data.

```python
def getFontFileDataInfo(self, fontName : str, isBold : bool, isItalic : bool, isExactStyle : bool) -> FontFileDataInfo
```

| Parameter | Type | Description |
| --- | --- | --- |
| fontName | str | font name |
| isBold | bool | the font style is bold or not |
| isItalic | bool | the font style is italic or not |
| isExactStyle | bool | whether to match the given bold/italic style exactly |

**Returns:** Data infomation of font file data.

### getFontSources() {#getfontsources}

Gets a copy of the array that contains the list of sources

```python
def getFontSources(self) -> list[FontSourceBase]
```

**Returns:** list[FontSourceBase]

### getFontSubstitutes(str) {#getfontsubstitutes}

Returns an array containing font substitute names to be used if original font is not present.

```python
def getFontSubstitutes(self, originalFontName : str) -> list[str]
```

| Parameter | Type | Description |
| --- | --- | --- |
| originalFontName | str | originalFontName |

**Returns:** An array containing font substitute names to be used if original font is not presented.

### isFontAvailable(str) {#isfontavailable}

Indicate whether the font is available.

```python
def isFontAvailable(self, fontName : str) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| fontName | str | font name |

**Returns:** true if font is available, otherwise false.

### setDefaultFontName(str) {#setdefaultfontname}

Sets the default font name.

```python
def setDefaultFontName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setFontExclusiveSources(list[FontSourceBase]) {#setfontexclusivesources}

Sets the fonts exclusive sources. Only fonts in the sources will be used.

```python
def setFontExclusiveSources(self, exclusiveSources : list[FontSourceBase]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| exclusiveSources | list[FontSourceBase] | An array of sources that contain TrueType fonts. |

**Returns:** None

### setFontFolder(str, bool) {#setfontfolder}

Sets the fonts folder

```python
def setFontFolder(self, fontFolder : str, recursive : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fontFolder | str | The folder that contains TrueType fonts. |
| recursive | bool | Determines whether or not to scan subfolders. |

**Returns:** None

### setFontFolders(list[str], bool) {#setfontfolders}

Sets the fonts folder

```python
def setFontFolders(self, fontFolders : list[str], recursive : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| fontFolders | list[str] | The folders that contains TrueType fonts. |
| recursive | bool | Determines whether or not to scan subfolders. |

**Returns:** None

### setFontSources(list[FontSourceBase]) {#setfontsources}

Sets the font sources.

```python
def setFontSources(self, sources : list[FontSourceBase]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sources | list[FontSourceBase] | An array of sources that contain TrueType fonts. |

**Returns:** None

### setFontSubstitutes(str, list[str]) {#setfontsubstitutes}

Font substitute names for given original font name.

```python
def setFontSubstitutes(self, originalFontName : str, substituteFontNames : list[str]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| originalFontName | str | Original font name. |
| substituteFontNames | list[str] | List of font substitute names to be used if original font is not presented. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

