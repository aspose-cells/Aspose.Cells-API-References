---
title: PageSetup.SetHtmlHeaderFooter
second_title: Aspose.Cells for .NET API Reference
description: PageSetup method. Sets section header/footer content with HTML rich text
type: docs
url: /net/aspose.cells/pagesetup/sethtmlheaderfooter/
---
## PageSetup.SetHtmlHeaderFooter method

Sets section header/footer content with HTML rich text.

```csharp
public void SetHtmlHeaderFooter(HeaderFooterType type, int section, string htmlScripts)
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | HeaderFooterType | Header/footer type. |
| section | Int32 | Zero-based section index. |
| htmlScripts | String | HTML rich text string. |

### Remarks

Requires [`IsHFDiffOddEven`](../ishfdiffoddeven/) = true for EvenHeader / EvenFooter.

Requires [`IsHFDiffFirst`](../ishfdifffirst/) = true for FirstPageHeader / FirstPageFooter.

### See Also

* enum [HeaderFooterType](../../headerfootertype/)
* class [PageSetup](../)
* namespace [Aspose.Cells](../../../aspose.cells/)
* assembly [Aspose.Cells](../../../)


