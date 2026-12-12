---
title: "LightCellsDataHandler Class"
linktitle: "LightCellsDataHandler"
articleTitle: "LightCellsDataHandler"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LightCellsDataHandler class. Represents cells data handler for reading large spreadsheet files in light weight mode."
type: docs
weight: 3660
url: "/python-java/asposecells.api/lightcellsdatahandler/"
keywords: "LightCellsDataHandler, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LightCellsDataHandler class

Represents cells data handler for reading large spreadsheet files in light weight mode.

```python
class LightCellsDataHandler
```

## Methods

| Name | Description |
| --- | --- |
| [processCell](#processcell)(Cell) | Starts to process one cell. |
| [processRow](#processrow)(Row) | Starts to process one row. |
| [startCell](#startcell)(int) | Prepares to process a cell. |
| [startRow](#startrow)(int) | Prepares to process a row. |
| [startSheet](#startsheet)(Worksheet) | Starts to process a worksheet. |

### processCell(Cell) {#processcell}

Starts to process one cell.

```python
def processCell(self, cell : Cell) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| cell | Cell |  |

**Returns:** whether this cell needs to be kept in cells model of current sheet. Commonly it should be false so that all cells will not be kept in memory after being processed and then memory be saved. For some special purpose such as user needs to access some cells later after the whole workbook having been processed, user can make this method return true to keep those special cells in Cells model and access them later by APIs such as Cells[row, column]. However, keeping cells data in Cells model will requires more memory and if all cells are kept then reading template file in LightCells mode will become same with reading it in normal way.

### processRow(Row) {#processrow}

Starts to process one row.

```python
def processRow(self, row : Row) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | Row |  |

**Returns:** whether this row's cells need to be processed. false to ignore all cells in this row.

### startCell(int) {#startcell}

Prepares to process a cell.

```python
def startCell(self, columnIndex : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int | column index of the cell to be processed |

**Returns:** whether this cell needs to be processed. false to ignore the cell and check the next one until reach the end of cells data of current row

### startRow(int) {#startrow}

Prepares to process a row.

```python
def startRow(self, rowIndex : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int | the index of next row to be processed |

**Returns:** whether this row(properties or cells data) needs to be processed. false to ignore this row and its cells and check the next row.

### startSheet(Worksheet) {#startsheet}

Starts to process a worksheet.

```python
def startSheet(self, sheet : Worksheet) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheet | Worksheet | the worksheet to read cells data. |

**Returns:** whether this sheet's cells data needs to be processed. false to ignore this sheet.

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

