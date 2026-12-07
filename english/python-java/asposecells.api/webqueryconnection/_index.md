---
title: "WebQueryConnection Class"
linktitle: "WebQueryConnection"
articleTitle: "WebQueryConnection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.WebQueryConnection class. Specifies the properties for a web query source. A web query will retrieve data from HTML tables, and can also supp..."
type: docs
weight: 8190
url: "/python-java/asposecells.api/webqueryconnection/"
keywords: "WebQueryConnection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## WebQueryConnection class

Specifies the properties for a web query source. A web query will retrieve data from HTML tables, and can also supply HTTP "Get" parameters to be processed by the web server in generating the HTML by including the parameters and parameter elements.

```python
class WebQueryConnection : ExternalConnection
```

## Methods

| Name | Description |
| --- | --- |
| [getBackgroundRefresh](../../asposecells.api/externalconnection/#getbackgroundrefresh)() | Indicates whether the connection can be refreshed in the background (asynchronously). true if preferred usage of the connection is to refresh asynchronously in the background; false if preferred usage of the connection is to refresh synchronously in the foreground. |
| [getClassType](#getclasstype)() | Gets the type of this ExternalConnection object. See ExternalConnectionClassType |
| [getCommand](../../asposecells.api/externalconnection/#getcommand)() | The string containing the database command to pass to the data provider API that will interact with the external source in order to retrieve data |
| [getCommandType](../../asposecells.api/externalconnection/#getcommandtype)() | Specifies the OLE DB command type. 1. Query specifies a cube name 2. Query specifies a SQL statement 3. Query specifies a table name 4. Query specifies that default information has been given, and it is up to the provider how to interpret. 5. Query is against a web based List Data Provider. See OLEDBCommandType |
| [getConnectionDescription](../../asposecells.api/externalconnection/#getconnectiondescription)() | Specifies the user description for this connection |
| [getConnectionFile](#getconnectionfile)() | Gets the connection file. |
| [getConnectionId](../../asposecells.api/externalconnection/#getconnectionid)() | :deprecated: Use ExternalConnection.Id property instead. |
| [getConnectionString](../../asposecells.api/externalconnection/#getconnectionstring)() | The connection information string is used to make contact with an OLE DB or ODBC data source. |
| [getCredentials](../../asposecells.api/externalconnection/#getcredentials)() | :deprecated: Use ExternalConnection.CredentialsMethodType property instead. |
| [getCredentialsMethodType](../../asposecells.api/externalconnection/#getcredentialsmethodtype)() | Specifies the authentication method to be used when establishing (or re-establishing) the connection. See CredentialsMethodType |
| [getEditPage](#geteditpage)() | :deprecated: Use WebQueryConnection.EditWebPage property instead. |
| [getEditWebPage](#geteditwebpage)() | The URL of the user-facing web page showing the web query data. This URL is persisted in the case that sourceData="true" and url has been redirected to reference an XML file. Then the user-facing page can be shown in the UI, and the XML data can be retrieved behind the scenes. |
| [getHtmlFormat](#gethtmlformat)() | How to handle formatting from the HTML source when bringing web query data into the worksheet. Relevant when sourceData is True. See HtmlFormatHandlingType |
| [getId](../../asposecells.api/externalconnection/#getid)() | Gets the id of the connection. |
| [getKeepAlive](../../asposecells.api/externalconnection/#getkeepalive)() | True when the spreadsheet application should make efforts to keep the connection open. When false, the application should close the connection after retrieving the information. |
| [getName](../../asposecells.api/externalconnection/#getname)() | Specifies the name of the connection. Each connection must have a unique name. |
| [getOdcFile](../../asposecells.api/externalconnection/#getodcfile)() | Specifies the full path to external connection file from which this connection was created. If a connection fails during an attempt to refresh data, and reconnectionMethod=1, then the spreadsheet application will try again using information from the external connection file instead of the connection object embedded within the workbook. |
| [getOnlyUseConnectionFile](../../asposecells.api/externalconnection/#getonlyuseconnectionfile)() | Indicates whether the spreadsheet application should always and only use the connection information in the external connection file indicated by the odcFile attribute when the connection is refreshed. If false, then the spreadsheet application should follow the procedure indicated by the reconnectionMethod attribute |
| [getParameters](../../asposecells.api/externalconnection/#getparameters)() | Gets ConnectionParameterCollection for an ODBC or web query. |
| [getPost](#getpost)() | Returns or sets the string used with the post method of inputting data into a web server to return data from a web query. |
| [getPowerQueryFormula](../../asposecells.api/externalconnection/#getpowerqueryformula)() | Gets the definition of power query formula. |
| [getReconnectionMethod](../../asposecells.api/externalconnection/#getreconnectionmethod)() | :deprecated: Use ExternalConnection.ReconnectionMethodType property instead. |
| [getReconnectionMethodType](../../asposecells.api/externalconnection/#getreconnectionmethodtype)() | Specifies what the spreadsheet application should do when a connection fails. The default value is ReConnectionMethodType.Required. See ReConnectionMethodType |
| [getRefreshInternal](../../asposecells.api/externalconnection/#getrefreshinternal)() | Specifies the number of minutes between automatic refreshes of the connection. |
| [getRefreshOnLoad](../../asposecells.api/externalconnection/#getrefreshonload)() | True if this connection should be refreshed when opening the file; otherwise, false. |
| [getSSOId](../../asposecells.api/externalconnection/#getssoid)() | Identifier for Single Sign On (SSO) used for authentication between an intermediate spreadsheetML server and the external data source. |
| [getSaveData](../../asposecells.api/externalconnection/#getsavedata)() | True if the external data fetched over the connection to populate a table is to be saved with the workbook; otherwise, false. |
| [getSavePassword](../../asposecells.api/externalconnection/#getsavepassword)() | True if the password is to be saved as part of the connection string; otherwise, False. |
| [getSecondCommand](../../asposecells.api/externalconnection/#getsecondcommand)() | Specifies a second command text string that is persisted when PivotTable server-based page fields are in use. For ODBC connections, serverCommand is usually a broader query than command (no WHERE clause is present in the former). Based on these 2 commands(Command and ServerCommand), parameter UI can be populated and parameterized queries can be constructed |
| [getSourceFile](../../asposecells.api/externalconnection/#getsourcefile)() | Used when the external data source is file-based. When a connection to such a data source fails, the spreadsheet application attempts to connect directly to this file. May be expressed in URI or system-specific file path notation. |
| [getSourceType](../../asposecells.api/externalconnection/#getsourcetype)() | Gets the external connection DataSource type. See ConnectionDataSourceType |
| [getType](../../asposecells.api/externalconnection/#gettype)() | :deprecated: Use ExternalConnection.SourceType property instead. |
| [getUrl](#geturl)() | URL to use to refresh external data. |
| [isConsecutive](#isconsecutive)() | Flag indicating whether consecutive delimiters should be treated as just one delimiter. |
| [isDeleted](../../asposecells.api/externalconnection/#isdeleted)() | Indicates whether the associated workbook connection has been deleted. true if the connection has been deleted; otherwise, false. |
| [isHtmlTables](#ishtmltables)() | Flag indicating whether web queries should only work on HTML tables. |
| [isNew](../../asposecells.api/externalconnection/#isnew)() | True if the connection has not been refreshed for the first time; otherwise, false. This state can happen when the user saves the file before a query has finished returning. |
| [isParsePre](#isparsepre)() | Flag indicating whether data contained within HTML PRE tags in the web page is parsed into columns when you import the page into a query table. |
| [isSameSettings](#issamesettings)() | Flag indicating whether to parse all tables inside a PRE block with the same width settings as the first row. |
| [isTextDates](#istextdates)() | Flag indicating whether dates should be imported into cells in the worksheet as text rather than dates. |
| [isXl2000](#isxl2000)() | This flag exists for backward compatibility with older existing spreadsheet files, and is set to true if this web query was refreshed in a spreadsheet application newer than or equal to Microsoft Excel 2000. This is an optional attribute that can be ignored. |
| [isXl97](#isxl97)() | This flag exists for backward compatibility with older existing spreadsheet files, and is set to true if this web query was created in Microsoft Excel 97. This is an optional attribute that can be ignored. |
| [isXml](#isxml)() | true if the web query source is XML (versus HTML), otherwise false. |
| [isXmlSourceData](#isxmlsourcedata)() | Flag indicating that XML source data should be imported instead of the HTML table itself. |
| [setBackgroundRefresh](../../asposecells.api/externalconnection/#setbackgroundrefresh)(bool) | Indicates whether the connection can be refreshed in the background (asynchronously). true if preferred usage of the connection is to refresh asynchronously in the background; false if preferred usage of the connection is to refresh synchronously in the foreground. |
| [setCommand](../../asposecells.api/externalconnection/#setcommand)(str) | The string containing the database command to pass to the data provider API that will interact with the external source in order to retrieve data |
| [setCommandType](../../asposecells.api/externalconnection/#setcommandtype)(int) | Specifies the OLE DB command type. 1. Query specifies a cube name 2. Query specifies a SQL statement 3. Query specifies a table name 4. Query specifies that default information has been given, and it is up to the provider how to interpret. 5. Query is against a web based List Data Provider. See OLEDBCommandType |
| [setConnectionDescription](../../asposecells.api/externalconnection/#setconnectiondescription)(str) | Specifies the user description for this connection |
| [setConnectionString](../../asposecells.api/externalconnection/#setconnectionstring)(str) | The connection information string is used to make contact with an OLE DB or ODBC data source. |
| [setConsecutive](#setconsecutive)(bool) | Flag indicating whether consecutive delimiters should be treated as just one delimiter. |
| [setCredentials](../../asposecells.api/externalconnection/#setcredentials)(int) | :deprecated: Use ExternalConnection.CredentialsMethodType property instead. |
| [setCredentialsMethodType](../../asposecells.api/externalconnection/#setcredentialsmethodtype)(int) | Specifies the authentication method to be used when establishing (or re-establishing) the connection. See CredentialsMethodType |
| [setDeleted](../../asposecells.api/externalconnection/#setdeleted)(bool) | Indicates whether the associated workbook connection has been deleted. true if the connection has been deleted; otherwise, false. |
| [setEditPage](#seteditpage)(str) | :deprecated: Use WebQueryConnection.EditWebPage property instead. |
| [setEditWebPage](#seteditwebpage)(str) | The URL of the user-facing web page showing the web query data. This URL is persisted in the case that sourceData="true" and url has been redirected to reference an XML file. Then the user-facing page can be shown in the UI, and the XML data can be retrieved behind the scenes. |
| [setHtmlFormat](#sethtmlformat)(int) | How to handle formatting from the HTML source when bringing web query data into the worksheet. Relevant when sourceData is True. See HtmlFormatHandlingType |
| [setHtmlTables](#sethtmltables)(bool) | Flag indicating whether web queries should only work on HTML tables. |
| [setKeepAlive](../../asposecells.api/externalconnection/#setkeepalive)(bool) | True when the spreadsheet application should make efforts to keep the connection open. When false, the application should close the connection after retrieving the information. |
| [setName](../../asposecells.api/externalconnection/#setname)(str) | Specifies the name of the connection. Each connection must have a unique name. |
| [setNew](../../asposecells.api/externalconnection/#setnew)(bool) | True if the connection has not been refreshed for the first time; otherwise, false. This state can happen when the user saves the file before a query has finished returning. |
| [setOdcFile](../../asposecells.api/externalconnection/#setodcfile)(str) | Specifies the full path to external connection file from which this connection was created. If a connection fails during an attempt to refresh data, and reconnectionMethod=1, then the spreadsheet application will try again using information from the external connection file instead of the connection object embedded within the workbook. |
| [setOnlyUseConnectionFile](../../asposecells.api/externalconnection/#setonlyuseconnectionfile)(bool) | Indicates whether the spreadsheet application should always and only use the connection information in the external connection file indicated by the odcFile attribute when the connection is refreshed. If false, then the spreadsheet application should follow the procedure indicated by the reconnectionMethod attribute |
| [setParsePre](#setparsepre)(bool) | Flag indicating whether data contained within HTML PRE tags in the web page is parsed into columns when you import the page into a query table. |
| [setPost](#setpost)(str) | Returns or sets the string used with the post method of inputting data into a web server to return data from a web query. |
| [setReconnectionMethod](../../asposecells.api/externalconnection/#setreconnectionmethod)(int) | :deprecated: Use ExternalConnection.ReconnectionMethodType property instead. |
| [setReconnectionMethodType](../../asposecells.api/externalconnection/#setreconnectionmethodtype)(int) | Specifies what the spreadsheet application should do when a connection fails. The default value is ReConnectionMethodType.Required. See ReConnectionMethodType |
| [setRefreshInternal](../../asposecells.api/externalconnection/#setrefreshinternal)(int) | Specifies the number of minutes between automatic refreshes of the connection. |
| [setRefreshOnLoad](../../asposecells.api/externalconnection/#setrefreshonload)(bool) | True if this connection should be refreshed when opening the file; otherwise, false. |
| [setSSOId](../../asposecells.api/externalconnection/#setssoid)(str) | Identifier for Single Sign On (SSO) used for authentication between an intermediate spreadsheetML server and the external data source. |
| [setSameSettings](#setsamesettings)(bool) | Flag indicating whether to parse all tables inside a PRE block with the same width settings as the first row. |
| [setSaveData](../../asposecells.api/externalconnection/#setsavedata)(bool) | True if the external data fetched over the connection to populate a table is to be saved with the workbook; otherwise, false. |
| [setSavePassword](../../asposecells.api/externalconnection/#setsavepassword)(bool) | True if the password is to be saved as part of the connection string; otherwise, False. |
| [setSecondCommand](../../asposecells.api/externalconnection/#setsecondcommand)(str) | Specifies a second command text string that is persisted when PivotTable server-based page fields are in use. For ODBC connections, serverCommand is usually a broader query than command (no WHERE clause is present in the former). Based on these 2 commands(Command and ServerCommand), parameter UI can be populated and parameterized queries can be constructed |
| [setSourceFile](../../asposecells.api/externalconnection/#setsourcefile)(str) | Used when the external data source is file-based. When a connection to such a data source fails, the spreadsheet application attempts to connect directly to this file. May be expressed in URI or system-specific file path notation. |
| [setSourceType](../../asposecells.api/externalconnection/#setsourcetype)(int) | Sets the external connection DataSource type. See ConnectionDataSourceType |
| [setTextDates](#settextdates)(bool) | Flag indicating whether dates should be imported into cells in the worksheet as text rather than dates. |
| [setType](../../asposecells.api/externalconnection/#settype)(int) | :deprecated: Use ExternalConnection.SourceType property instead. |
| [setUrl](#seturl)(str) | URL to use to refresh external data. |
| [setXl2000](#setxl2000)(bool) | This flag exists for backward compatibility with older existing spreadsheet files, and is set to true if this web query was refreshed in a spreadsheet application newer than or equal to Microsoft Excel 2000. This is an optional attribute that can be ignored. |
| [setXl97](#setxl97)(bool) | This flag exists for backward compatibility with older existing spreadsheet files, and is set to true if this web query was created in Microsoft Excel 97. This is an optional attribute that can be ignored. |
| [setXml](#setxml)(bool) | true if the web query source is XML (versus HTML), otherwise false. |
| [setXmlSourceData](#setxmlsourcedata)(bool) | Flag indicating that XML source data should be imported instead of the HTML table itself. |

### getClassType() {#getclasstype}

Gets the type of this ExternalConnection object. See ExternalConnectionClassType

```python
def getClassType(self) -> int
```

**Returns:** int

### getConnectionFile() {#getconnectionfile}

Gets the connection file.

```python
def getConnectionFile(self) -> str
```

**Returns:** str

### getEditPage() {#geteditpage}

:deprecated: Use WebQueryConnection.EditWebPage property instead.

```python
def getEditPage(self) -> str
```

**Returns:** str

### getEditWebPage() {#geteditwebpage}

The URL of the user-facing web page showing the web query data. This URL is persisted in the case that sourceData="true" and url has been redirected to reference an XML file. Then the user-facing page can be shown in the UI, and the XML data can be retrieved behind the scenes.

```python
def getEditWebPage(self) -> str
```

**Returns:** str

### getHtmlFormat() {#gethtmlformat}

How to handle formatting from the HTML source when bringing web query data into the worksheet. Relevant when sourceData is True. See HtmlFormatHandlingType

```python
def getHtmlFormat(self) -> int
```

**Returns:** int

### getPost() {#getpost}

Returns or sets the string used with the post method of inputting data into a web server to return data from a web query.

```python
def getPost(self) -> str
```

**Returns:** str

### getUrl() {#geturl}

URL to use to refresh external data.

```python
def getUrl(self) -> str
```

**Returns:** str

### isConsecutive() {#isconsecutive}

Flag indicating whether consecutive delimiters should be treated as just one delimiter.

```python
def isConsecutive(self) -> bool
```

**Returns:** bool

### isHtmlTables() {#ishtmltables}

Flag indicating whether web queries should only work on HTML tables.

```python
def isHtmlTables(self) -> bool
```

**Returns:** bool

### isParsePre() {#isparsepre}

Flag indicating whether data contained within HTML PRE tags in the web page is parsed into columns when you import the page into a query table.

```python
def isParsePre(self) -> bool
```

**Returns:** bool

### isSameSettings() {#issamesettings}

Flag indicating whether to parse all tables inside a PRE block with the same width settings as the first row.

```python
def isSameSettings(self) -> bool
```

**Returns:** bool

### isTextDates() {#istextdates}

Flag indicating whether dates should be imported into cells in the worksheet as text rather than dates.

```python
def isTextDates(self) -> bool
```

**Returns:** bool

### isXl2000() {#isxl2000}

This flag exists for backward compatibility with older existing spreadsheet files, and is set to true if this web query was refreshed in a spreadsheet application newer than or equal to Microsoft Excel 2000. This is an optional attribute that can be ignored.

```python
def isXl2000(self) -> bool
```

**Returns:** bool

### isXl97() {#isxl97}

This flag exists for backward compatibility with older existing spreadsheet files, and is set to true if this web query was created in Microsoft Excel 97. This is an optional attribute that can be ignored.

```python
def isXl97(self) -> bool
```

**Returns:** bool

### isXml() {#isxml}

true if the web query source is XML (versus HTML), otherwise false.

```python
def isXml(self) -> bool
```

**Returns:** bool

### isXmlSourceData() {#isxmlsourcedata}

Flag indicating that XML source data should be imported instead of the HTML table itself.

```python
def isXmlSourceData(self) -> bool
```

**Returns:** bool

### setConsecutive(bool) {#setconsecutive}

Flag indicating whether consecutive delimiters should be treated as just one delimiter.

```python
def setConsecutive(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEditPage(str) {#seteditpage}

:deprecated: Use WebQueryConnection.EditWebPage property instead.

```python
def setEditPage(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setEditWebPage(str) {#seteditwebpage}

The URL of the user-facing web page showing the web query data. This URL is persisted in the case that sourceData="true" and url has been redirected to reference an XML file. Then the user-facing page can be shown in the UI, and the XML data can be retrieved behind the scenes.

```python
def setEditWebPage(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setHtmlFormat(int) {#sethtmlformat}

How to handle formatting from the HTML source when bringing web query data into the worksheet. Relevant when sourceData is True. See HtmlFormatHandlingType

```python
def setHtmlFormat(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHtmlTables(bool) {#sethtmltables}

Flag indicating whether web queries should only work on HTML tables.

```python
def setHtmlTables(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setParsePre(bool) {#setparsepre}

Flag indicating whether data contained within HTML PRE tags in the web page is parsed into columns when you import the page into a query table.

```python
def setParsePre(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPost(str) {#setpost}

Returns or sets the string used with the post method of inputting data into a web server to return data from a web query.

```python
def setPost(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSameSettings(bool) {#setsamesettings}

Flag indicating whether to parse all tables inside a PRE block with the same width settings as the first row.

```python
def setSameSettings(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTextDates(bool) {#settextdates}

Flag indicating whether dates should be imported into cells in the worksheet as text rather than dates.

```python
def setTextDates(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setUrl(str) {#seturl}

URL to use to refresh external data.

```python
def setUrl(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setXl2000(bool) {#setxl2000}

This flag exists for backward compatibility with older existing spreadsheet files, and is set to true if this web query was refreshed in a spreadsheet application newer than or equal to Microsoft Excel 2000. This is an optional attribute that can be ignored.

```python
def setXl2000(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setXl97(bool) {#setxl97}

This flag exists for backward compatibility with older existing spreadsheet files, and is set to true if this web query was created in Microsoft Excel 97. This is an optional attribute that can be ignored.

```python
def setXl97(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setXml(bool) {#setxml}

true if the web query source is XML (versus HTML), otherwise false.

```python
def setXml(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setXmlSourceData(bool) {#setxmlsourcedata}

Flag indicating that XML source data should be imported instead of the HTML table itself.

```python
def setXmlSourceData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [ExternalConnection](../externalconnection/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

