---
title: "LightCellsDataProvider Class"
linktitle: "LightCellsDataProvider"
articleTitle: "LightCellsDataProvider"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LightCellsDataProvider class. Represents Data provider for saving large spreadsheet files in light weight mode."
type: docs
weight: 3670
url: "/python-java/asposecells.api/lightcellsdataprovider/"
keywords: "LightCellsDataProvider, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LightCellsDataProvider class

Represents Data provider for saving large spreadsheet files in light weight mode.

```python
class LightCellsDataProvider
```

## Methods

| Name | Description |
| --- | --- |
| [isGatherString](#isgatherstring)() | Checks whether the current string value of cell needs to be gathered into a global pool. |
| [nextCell](#nextcell)() | Gets next cell to be saved. |
| [nextRow](#nextrow)() | Gets the next row to be saved. |
| [startCell](#startcell)(Cell) | Starts to save data of one cell. |
| [startRow](#startrow)(Row) | Starts to save data of one row. |
| [startSheet](#startsheet)(int) | Starts to save a worksheet. |

### isGatherString() {#isgatherstring}

Checks whether the current string value of cell needs to be gathered into a global pool.

```python
def isGatherString(self) -> bool
```

**Returns:** bool

### nextCell() {#nextcell}

Gets next cell to be saved.

```python
def nextCell(self) -> int
```

**Returns:** int

### nextRow() {#nextrow}

Gets the next row to be saved.

```python
def nextRow(self) -> int
```

**Returns:** int

### startCell(Cell) {#startcell}

Starts to save data of one cell.

```python
def startCell(self, cell : Cell) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cell | Cell |  |

**Returns:** None

### startRow(Row) {#startrow}

Starts to save data of one row.

```python
def startRow(self, row : Row) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | Row |  |

**Returns:** None

### startSheet(int) {#startsheet}

Starts to save a worksheet.

```python
def startSheet(self, sheetIndex : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetIndex | int | index of current sheet to be saved. |

**Returns:** true if this provider will provide data for the given sheet; false if given sheet should use its normal data model(Cells).

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

