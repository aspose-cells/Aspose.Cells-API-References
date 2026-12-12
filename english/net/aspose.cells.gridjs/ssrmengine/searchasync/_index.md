---
title: SsrmEngine.SearchAsync
second_title: Aspose.Cells for .NET API Reference
description: SsrmEngine method. Runs an Excelstyle search over the sheet blocks of the requested generation and returns the ordered matches. Throws SsrmQueueFullException HTTP 429 when the search queue is saturated
type: docs
url: /net/aspose.cells.gridjs/ssrmengine/searchasync/
---
## SsrmEngine.SearchAsync method

Runs an Excel-style search over the sheet blocks of the requested generation and returns the ordered matches. Throws [`SsrmQueueFullException`](../../ssrmqueuefullexception/) (HTTP 429) when the search queue is saturated.

```csharp
public Task<SsrmSearchResult> SearchAsync(string uid, string sheetId, string generationId, 
    string queryText, string lookin, string within, string searchBy, bool isCaseSense, 
    bool matchWhole, int maxResults, CancellationToken ct)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | The workbook uid. |
| sheetId | String | The sheet id, e.g. "s0"; ignored when *within* is "workbook". |
| generationId | String | The generation to scan; empty means the current generation. |
| queryText | String | The text or formula to search for. |
| lookin | String | What to scan: "values" (default) or "formulas". |
| within | String | Search scope: "sheet" (default, one sheet) or "workbook" ( all SSRM sheets). |
| searchBy | String | Match layout: "row" (default) or "column". |
| isCaseSense | Boolean | Whether matching is case-sensitive. |
| matchWhole | Boolean | Whether only whole-cell matches count. |
| maxResults | Int32 | Maximum number of matches to return; the scan itself is capped at a hard limit of 5000. |
| ct | CancellationToken | Cancellation token observing the caller's request lifetime. |

### Return Value

The search result with match coordinates, display text and hit kind.

### See Also

* class [SsrmSearchResult](../../ssrmsearchresult/)
* class [SsrmEngine](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


