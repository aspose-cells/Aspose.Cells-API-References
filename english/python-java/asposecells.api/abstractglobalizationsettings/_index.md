---
title: "AbstractGlobalizationSettings Class"
linktitle: "AbstractGlobalizationSettings"
articleTitle: "AbstractGlobalizationSettings"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AbstractGlobalizationSettings class. Represents the globalization settings."
type: docs
weight: 60
url: "/python-java/asposecells.api/abstractglobalizationsettings/"
keywords: "AbstractGlobalizationSettings, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AbstractGlobalizationSettings class

Represents the globalization settings.

```python
class AbstractGlobalizationSettings
```

## Constructors

| Name | Description |
| --- | --- |
| [AbstractGlobalizationSettings](#constructor)() | Initializes a new instance of the AbstractGlobalizationSettings class. |

## Methods

| Name | Description |
| --- | --- |
| [compare](#compare)(str, str, bool) | Compares two string values according to certain collation rules. |
| [getCollationKey](#getcollationkey)(str, bool) | Transforms the string into a comparable object according to certain collation rules. |

### AbstractGlobalizationSettings() {#constructor}

Initializes a new instance of the AbstractGlobalizationSettings class.

### compare(str, str, bool) {#compare}

Compares two string values according to certain collation rules.

```python
def compare(self, v1 : str, v2 : str, ignoreCase : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | str | the first string |
| v2 | str | the second string |
| ignoreCase | bool | whether ignore case when comparing values |

**Returns:** Integer that indicates the lexical relationship between the two comparands

### getCollationKey(str, bool) {#getcollationkey}

Transforms the string into a comparable object according to certain collation rules.

```python
def getCollationKey(self, v : str, ignoreCase : bool) -> Comparable
```

| Parameter | Type | Description |
| --- | --- | --- |
| v | str | String value needs to be compared with others. |
| ignoreCase | bool | whether ignore case when comparing values |

**Returns:** Object can be used to compare or sort string values

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

