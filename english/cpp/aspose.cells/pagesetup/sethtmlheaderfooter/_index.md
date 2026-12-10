---
title: Aspose::Cells::PageSetup::SetHtmlHeaderFooter method
linktitle: SetHtmlHeaderFooter
second_title: Aspose.Cells for C++ API Reference
description: 'Aspose::Cells::PageSetup::SetHtmlHeaderFooter method. Sets section header/footer content with HTML rich text in C++.'
type: docs
weight: 10500
url: /cpp/aspose.cells/pagesetup/sethtmlheaderfooter/
---
## PageSetup::SetHtmlHeaderFooter(HeaderFooterType, int32_t, const U16String\&) method


Sets section header/footer content with HTML rich text.

```cpp
void Aspose::Cells::PageSetup::SetHtmlHeaderFooter(HeaderFooterType type, int32_t section, const U16String &htmlScripts)
```


| Parameter | Type | Description |
| --- | --- | --- |
| type | HeaderFooterType | Header/footer type. |
| section | int32_t | Zero-based section index. |
| htmlScripts | const U16String\& | HTML rich text string. |
## Remarks



Requires [IsHFDiffOddEven](../ishfdiffoddeven/) = true for EvenHeader / EvenFooter.

Requires [IsHFDiffFirst](../ishfdifffirst/) = true for FirstPageHeader / FirstPageFooter.
## See Also

* Class [Vector](../../vector/)
* Enum [HeaderFooterType](../../headerfootertype/)
* Class [U16String](../../u16string/)
* Class [PageSetup](../)
* Namespace [Aspose::Cells](../../)
* Library [Aspose.Cells for C++](../../../)
## PageSetup::SetHtmlHeaderFooter(HeaderFooterType, int32_t, const char16_t*) method


Sets section header/footer content with HTML rich text.

```cpp
void Aspose::Cells::PageSetup::SetHtmlHeaderFooter(HeaderFooterType type, int32_t section, const char16_t *htmlScripts)
```


| Parameter | Type | Description |
| --- | --- | --- |
| type | HeaderFooterType | Header/footer type. |
| section | int32_t | Zero-based section index. |
| htmlScripts | const char16_t* | HTML rich text string. |
## Remarks



Requires [IsHFDiffOddEven](../ishfdiffoddeven/) = true for EvenHeader / EvenFooter.

Requires [IsHFDiffFirst](../ishfdifffirst/) = true for FirstPageHeader / FirstPageFooter.
## See Also

* Class [Vector](../../vector/)
* Enum [HeaderFooterType](../../headerfootertype/)
* Class [PageSetup](../)
* Namespace [Aspose::Cells](../../)
* Library [Aspose.Cells for C++](../../../)
