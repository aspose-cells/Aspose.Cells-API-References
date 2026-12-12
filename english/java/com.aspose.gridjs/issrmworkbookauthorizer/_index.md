---
title: ISsrmWorkbookAuthorizer
second_title: Aspose.Cells for Java API Reference
description: Defines host policy for workbook-level SSRM access.
type: docs
url: /java/com.aspose.gridjs/issrmworkbookauthorizer/
---
```
public interface ISsrmWorkbookAuthorizer
```

Defines host policy for workbook-level SSRM access. Implement this interface whenever a user provider is configured.
## Methods

| Method | Description |
| --- | --- |
| [isAuthorized(String uid, String sheetId, int operation)](#isAuthorized-java.lang.String-java.lang.String-int-) | Returns true only when the current host principal may perform the operation on this workbook. |
### isAuthorized(String uid, String sheetId, int operation) {#isAuthorized-java.lang.String-java.lang.String-int-}
```
public abstract boolean isAuthorized(String uid, String sheetId, int operation)
```


Returns true only when the current host principal may perform the operation on this workbook.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid. |
| sheetId | java.lang.String | The sheet id, e.g. "s0". |
| operation | int | [CoWorkOperationType](../../com.aspose.gridjs/coworkoperationtype). The operation being authorized. |

**Returns:**
boolean - `true` if the current host principal may perform the operation; otherwise, `false`.
