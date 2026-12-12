---
title: Class SsrmOptions
second_title: Aspose.Cells for .NET API Reference
description: Aspose.Cells.GridJs.SsrmOptions class. Configures serverside row model behavior. SSRM is disabled when BlockRowSize is below MinBlockRowSize or IsWasm is enabled
type: docs
url: /net/aspose.cells.gridjs/ssrmoptions/
---
## SsrmOptions class

Configures server-side row model behavior. SSRM is disabled when [`BlockRowSize`](./blockrowsize/) is below [`MinBlockRowSize`](./minblockrowsize/) or [`IsWasm`](../config/iswasm/) is enabled.

```csharp
public class SsrmOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [SsrmOptions](ssrmoptions/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [AntiStarvationSlice](../../aspose.cells.gridjs/ssrmoptions/antistarvationslice/) { get; set; } | Gets or sets the number of demand slices processed per anti-starvation round. |
| [BlockRowSize](../../aspose.cells.gridjs/ssrmoptions/blockrowsize/) { get; set; } | Gets or sets the number of rows per block. A value below [`MinBlockRowSize`](./minblockrowsize/) disables SSRM. |
| [BuilderIdleTimeoutSeconds](../../aspose.cells.gridjs/ssrmoptions/builderidletimeoutseconds/) { get; set; } | Gets or sets the idle linger window, in seconds, during which a builder can be reused. |
| [CopyParallelism](../../aspose.cells.gridjs/ssrmoptions/copyparallelism/) { get; set; } | Gets or sets the parallelism used when copying generations. |
| [DiskTtl](../../aspose.cells.gridjs/ssrmoptions/diskttl/) { get; set; } | Gets or sets the disk block expiration time. Zero means no expiration; expiration scanning is not enabled in this phase. |
| [KeepGenerations](../../aspose.cells.gridjs/ssrmoptions/keepgenerations/) { get; set; } | Gets or sets the number of historical generations retained after a commit. |
| [MaxActiveBuilders](../../aspose.cells.gridjs/ssrmoptions/maxactivebuilders/) { get; set; } | Gets or sets the maximum number of active builders, including lingering builders. |
| [MaxDiskSizeMB](../../aspose.cells.gridjs/ssrmoptions/maxdisksizemb/) { get; set; } | Gets or sets the disk budget, in megabytes, for each sheet. Zero means unlimited. |
| [MaxQueuedTasksPerBuilder](../../aspose.cells.gridjs/ssrmoptions/maxqueuedtasksperbuilder/) { get; set; } | Gets or sets the maximum number of queued demands per builder before [`SsrmQueueFullException`](../ssrmqueuefullexception/) is thrown and the request maps to HTTP 429. |

## Methods

| Name | Description |
| --- | --- |
| [CopyTo](../../aspose.cells.gridjs/ssrmoptions/copyto/)(SsrmOptions) | Copies each option value to the specified target instance without replacing the target reference. |

## Fields

| Name | Description |
| --- | --- |
| const [MinBlockRowSize](../../aspose.cells.gridjs/ssrmoptions/minblockrowsize/) | Gets the minimum effective block row size. Values from 1 to MinBlockRowSize-1 disable SSRM, matching zero. |

### See Also

* namespace [Aspose.Cells.GridJs](../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../)


