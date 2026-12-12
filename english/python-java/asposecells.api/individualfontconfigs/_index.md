---
title: "IndividualFontConfigs Class"
linktitle: "IndividualFontConfigs"
articleTitle: "IndividualFontConfigs"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.IndividualFontConfigs class. Font configs for each Workbook object."
type: docs
weight: 3430
url: "/python-java/asposecells.api/individualfontconfigs/"
keywords: "IndividualFontConfigs, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## IndividualFontConfigs class

[Font](../font/) configs for each [Workbook](../workbook/) object.

```python
class IndividualFontConfigs
```

## Constructors

| Name | Description |
| --- | --- |
| [IndividualFontConfigs](#constructor)() | Initializes a new instance of the IndividualFontConfigs class. |

## Methods

| Name | Description |
| --- | --- |
| [getFontSources](#getfontsources)() | Gets a copy of the array that contains the list of sources |
| [getFontSubstitutes](#getfontsubstitutes)(str) | Returns an array containing font substitute names to be used if original font is not presented. |
| [setFontExclusiveSources](#setfontexclusivesources)(list[FontSourceBase]) | Sets the fonts exclusive sources. Only fonts in the sources will be used. |
| [setFontFolder](#setfontfolder)(str, bool) | Sets the fonts folder |
| [setFontFolders](#setfontfolders)(list[str], bool) | Sets the font folders |
| [setFontSources](#setfontsources)(list[FontSourceBase]) | Sets the font sources. |
| [setFontSubstitutes](#setfontsubstitutes)(str, list[str]) | Sets font substitute names for a given original font name. |

### IndividualFontConfigs() {#constructor}

Initializes a new instance of the IndividualFontConfigs class.

### getFontSources() {#getfontsources}

Gets a copy of the array that contains the list of sources

```python
def getFontSources(self) -> list[FontSourceBase]
```

**Returns:** list[FontSourceBase]

### getFontSubstitutes(str) {#getfontsubstitutes}

Returns an array containing font substitute names to be used if original font is not presented.

```python
def getFontSubstitutes(self, originalFontName : str) -> list[str]
```

| Parameter | Type | Description |
| --- | --- | --- |
| originalFontName | str | originalFontName |

**Returns:** An array containing font substitute names to be used if original font is not presented.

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

Sets the font folders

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

Sets font substitute names for a given original font name.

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

