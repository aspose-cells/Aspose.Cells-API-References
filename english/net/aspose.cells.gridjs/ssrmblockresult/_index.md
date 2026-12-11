---
title: Class SsrmBlockResult
second_title: Aspose.Cells for .NET API Reference
description: Aspose.Cells.GridJs.SsrmBlockResult class. One SSRM row block returned by SsrmBlockAsync carrying the gzipcompressed block payload together with the generation and version information the client needs to validate and place the block
type: docs
url: /net/aspose.cells.gridjs/ssrmblockresult/
---
## SsrmBlockResult class

One SSRM row block returned by [`SsrmBlockAsync`](../igridjsservice/ssrmblockasync/), carrying the gzip-compressed block payload together with the generation and version information the client needs to validate and place the block.

```csharp
public sealed class SsrmBlockResult
```

## Constructors

| Name | Description |
| --- | --- |
| [SsrmBlockResult](ssrmblockresult/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [CurrentGenerationId](../../aspose.cells.gridjs/ssrmblockresult/currentgenerationid/) { get; set; } | Gets or sets the engine's current generation id, so a caller can detect that the requested generation is no longer current and retry against it. |
| [DataVersion](../../aspose.cells.gridjs/ssrmblockresult/dataversion/) { get; set; } | Gets or sets the data version of the generation this block belongs to. |
| [GenerationId](../../aspose.cells.gridjs/ssrmblockresult/generationid/) { get; set; } | Gets or sets the generation id the block was read from. |
| [GzipBytes](../../aspose.cells.gridjs/ssrmblockresult/gzipbytes/) { get; set; } | Gets or sets the gzip-compressed JSON payload of the requested block. |
| [MetadataVersion](../../aspose.cells.gridjs/ssrmblockresult/metadataversion/) { get; set; } | Gets or sets the metadata version of the generation this block belongs to. |

### See Also

* namespace [Aspose.Cells.GridJs](../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../)


