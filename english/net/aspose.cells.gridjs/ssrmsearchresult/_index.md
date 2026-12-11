---
title: Class SsrmSearchResult
second_title: Aspose.Cells for .NET API Reference
description: Aspose.Cells.GridJs.SsrmSearchResult class. Result of a serverside SSRM search over the current generation
type: docs
url: /net/aspose.cells.gridjs/ssrmsearchresult/
---
## SsrmSearchResult class

Result of a server-side SSRM search over the current generation.

```csharp
public sealed class SsrmSearchResult
```

## Constructors

| Name | Description |
| --- | --- |
| [SsrmSearchResult](ssrmsearchresult/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [CurrentGenerationId](../../aspose.cells.gridjs/ssrmsearchresult/currentgenerationid/) { get; set; } | Gets or sets the engine's current generation id, so a stale request can retry against it. |
| [GenerationId](../../aspose.cells.gridjs/ssrmsearchresult/generationid/) { get; set; } | Gets or sets the generation id the matches were scanned from. |
| [Matches](../../aspose.cells.gridjs/ssrmsearchresult/matches/) { get; set; } | Gets or sets the ordered match list. |
| [Returned](../../aspose.cells.gridjs/ssrmsearchresult/returned/) { get; set; } | Gets or sets the number of matches returned in this response. |
| [Sheets](../../aspose.cells.gridjs/ssrmsearchresult/sheets/) { get; set; } | Gets or sets the sheets that participated in the search. |
| [Stale](../../aspose.cells.gridjs/ssrmsearchresult/stale/) { get; set; } | Gets or sets a value indicating the requested generation is no longer current and no scan was performed. |
| [Total](../../aspose.cells.gridjs/ssrmsearchresult/total/) { get; set; } | Gets or sets the total number of matches found, capped at the hard scan limit (5000). |
| [Truncated](../../aspose.cells.gridjs/ssrmsearchresult/truncated/) { get; set; } | Gets or sets a value indicating more matches exist than were returned. |

### See Also

* namespace [Aspose.Cells.GridJs](../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../)


