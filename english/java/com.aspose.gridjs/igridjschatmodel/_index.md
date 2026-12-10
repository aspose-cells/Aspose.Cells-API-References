---
title: IGridJsChatModel
second_title: Aspose.Cells for Java API Reference
description: Performs one model call.
type: docs
url: /java/com.aspose.gridjs/igridjschatmodel/
---
```
public interface IGridJsChatModel
```

Performs one model call. Returns the assistant message as JSON, preserving tool call IDs.
## Methods

| Method | Description |
| --- | --- |
| [completeAsync(String messagesJson, String toolsJson)](#completeAsync-java.lang.String-java.lang.String-) | Performs one model call. |
### completeAsync(String messagesJson, String toolsJson) {#completeAsync-java.lang.String-java.lang.String-}
```
public abstract Future completeAsync(String messagesJson, String toolsJson)
```


Performs one model call. Returns the assistant message as JSON, preserving tool call IDs.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| messagesJson | java.lang.String | The JSON array of chat messages. |
| toolsJson | java.lang.String | The JSON array of tool definitions available to the model. |

**Returns:**
java.util.concurrent.Future - A JSON object representing the assistant message, including any tool call IDs.
