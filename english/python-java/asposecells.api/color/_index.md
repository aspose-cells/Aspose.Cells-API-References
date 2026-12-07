---
title: "Color Class"
linktitle: "Color"
articleTitle: "Color"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Color class. Represents an ARGB (alpha, red, green, blue) color."
type: docs
weight: 1000
url: "/python-java/asposecells.api/color/"
keywords: "Color, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Color class

Represents an ARGB (alpha, red, green, blue) color.

```python
class Color
```

## Constructors

| Name | Description |
| --- | --- |
| [Color](#constructor)() | Initializes a new instance of the Color class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Any) | Tests whether the specified object is a Color object and is equivalent to this object. |
| [fromArgb](#fromargb)(int) | Creates a Color object from a 32-bit ARGB value. |
| [fromArgb](#fromargb_1)(int, int, int) | Creates a Color object from the specified 8-bit color values (red, green, and blue). The alpha value is implicitly 255 (fully opaque). Although this method allows a 32-bit value to be passed for each color component, the value of each component is limited to 8 bits. |
| [fromArgb](#fromargb_2)(int, int, int, int) | Creates a Color object from the four ARGB component (alpha,red, green, and blue) values. Although this method allows a 32-bit value to be passed for each component, the value of each component is limited to 8 bits. |
| [getA](#geta)() | Gets the alpha component value of this Color object. |
| [getAliceBlue](#getaliceblue)() | Get a system-defined color. |
| [getAntiqueWhite](#getantiquewhite)() | Get a system-defined color. |
| [getAqua](#getaqua)() | Get a system-defined color. |
| [getAquamarine](#getaquamarine)() | Get a system-defined color. |
| [getAzure](#getazure)() | Get a system-defined color. |
| [getB](#getb)() | Gets the blue component value of this Color object. |
| [getBeige](#getbeige)() | Get a system-defined color. |
| [getBisque](#getbisque)() | Get a system-defined color. |
| [getBlack](#getblack)() | Get a system-defined color. |
| [getBlanchedAlmond](#getblanchedalmond)() | Get a system-defined color. |
| [getBlue](#getblue)() | Get a system-defined color. |
| [getBlueViolet](#getblueviolet)() | Get a system-defined color. |
| [getBrown](#getbrown)() | Get a system-defined color. |
| [getBurlyWood](#getburlywood)() | Get a system-defined color. |
| [getCadetBlue](#getcadetblue)() | Get a system-defined color. |
| [getChartreuse](#getchartreuse)() | Get a system-defined color. |
| [getChocolate](#getchocolate)() | Get a system-defined color. |
| [getCoral](#getcoral)() | Get a system-defined color. |
| [getCornflowerBlue](#getcornflowerblue)() | Get a system-defined color. |
| [getCornsilk](#getcornsilk)() | Get a system-defined color. |
| [getCrimson](#getcrimson)() | Get a system-defined color. |
| [getCyan](#getcyan)() | Get a system-defined color. |
| [getDarkBlue](#getdarkblue)() | Get a system-defined color. |
| [getDarkCyan](#getdarkcyan)() | Get a system-defined color. |
| [getDarkGoldenrod](#getdarkgoldenrod)() | Get a system-defined color. |
| [getDarkGray](#getdarkgray)() | Get a system-defined color. |
| [getDarkGreen](#getdarkgreen)() | Get a system-defined color. |
| [getDarkKhaki](#getdarkkhaki)() | Get a system-defined color. |
| [getDarkMagenta](#getdarkmagenta)() | Get a system-defined color. |
| [getDarkOliveGreen](#getdarkolivegreen)() | Get a system-defined color. |
| [getDarkOrange](#getdarkorange)() | Get a system-defined color. |
| [getDarkOrchid](#getdarkorchid)() | Get a system-defined color. |
| [getDarkRed](#getdarkred)() | Get a system-defined color. |
| [getDarkSalmon](#getdarksalmon)() | Get a system-defined color. |
| [getDarkSeaGreen](#getdarkseagreen)() | Get a system-defined color. |
| [getDarkSlateBlue](#getdarkslateblue)() | Get a system-defined color. |
| [getDarkSlateGray](#getdarkslategray)() | Get a system-defined color. |
| [getDarkTurquoise](#getdarkturquoise)() | Get a system-defined color. |
| [getDarkViolet](#getdarkviolet)() | Get a system-defined color. |
| [getDeepPink](#getdeeppink)() | Get a system-defined color. |
| [getDeepSkyBlue](#getdeepskyblue)() | Get a system-defined color. |
| [getDimGray](#getdimgray)() | Get a system-defined color. |
| [getDodgerBlue](#getdodgerblue)() | Get a system-defined color. |
| [getEmpty](#getempty)() | Get a system-defined empty color. |
| [getFirebrick](#getfirebrick)() | Get a system-defined color. |
| [getFloralWhite](#getfloralwhite)() | Get a system-defined color. |
| [getForestGreen](#getforestgreen)() | Get a system-defined color. |
| [getFuchsia](#getfuchsia)() | Get a system-defined color. |
| [getG](#getg)() | Gets the green component value of this Color object. |
| [getGainsboro](#getgainsboro)() | Get a system-defined color. |
| [getGhostWhite](#getghostwhite)() | Get a system-defined color. |
| [getGold](#getgold)() | Get a system-defined color. |
| [getGoldenrod](#getgoldenrod)() | Get a system-defined color. |
| [getGray](#getgray)() | Get a system-defined color. |
| [getGreen](#getgreen)() | Get a system-defined color. |
| [getGreenYellow](#getgreenyellow)() | Get a system-defined color. |
| [getHoneydew](#gethoneydew)() | Get a system-defined color. |
| [getHotPink](#gethotpink)() | Get a system-defined color. |
| [getIndianRed](#getindianred)() | Get a system-defined color. |
| [getIndigo](#getindigo)() | Get a system-defined color. |
| [getIvory](#getivory)() | Get a system-defined color. |
| [getKhaki](#getkhaki)() | Get a system-defined color. |
| [getLavender](#getlavender)() | Get a system-defined color. |
| [getLavenderBlush](#getlavenderblush)() | Get a system-defined color. |
| [getLawnGreen](#getlawngreen)() | Get a system-defined color. |
| [getLemonChiffon](#getlemonchiffon)() | Get a system-defined color. |
| [getLightBlue](#getlightblue)() | Get a system-defined color. |
| [getLightCoral](#getlightcoral)() | Get a system-defined color. |
| [getLightCyan](#getlightcyan)() | Get a system-defined color. |
| [getLightGoldenrodYellow](#getlightgoldenrodyellow)() | Get a system-defined color. |
| [getLightGray](#getlightgray)() | Get a system-defined color. |
| [getLightGreen](#getlightgreen)() | Get a system-defined color. |
| [getLightPink](#getlightpink)() | Get a system-defined color. |
| [getLightSalmon](#getlightsalmon)() | Get a system-defined color. |
| [getLightSeaGreen](#getlightseagreen)() | Get a system-defined color. |
| [getLightSkyBlue](#getlightskyblue)() | Get a system-defined color. |
| [getLightSlateGray](#getlightslategray)() | Get a system-defined color. |
| [getLightSteelBlue](#getlightsteelblue)() | Get a system-defined color. |
| [getLightYellow](#getlightyellow)() | Get a system-defined color. |
| [getLime](#getlime)() | Get a system-defined color. |
| [getLimeGreen](#getlimegreen)() | Get a system-defined color. |
| [getLinen](#getlinen)() | Get a system-defined color. |
| [getMagenta](#getmagenta)() | Get a system-defined color. |
| [getMaroon](#getmaroon)() | Get a system-defined color. |
| [getMediumAquamarine](#getmediumaquamarine)() | Get a system-defined color. |
| [getMediumBlue](#getmediumblue)() | Get a system-defined color. |
| [getMediumOrchid](#getmediumorchid)() | Get a system-defined color. |
| [getMediumPurple](#getmediumpurple)() | Get a system-defined color. |
| [getMediumSeaGreen](#getmediumseagreen)() | Get a system-defined color. |
| [getMediumSlateBlue](#getmediumslateblue)() | Get a system-defined color. |
| [getMediumSpringGreen](#getmediumspringgreen)() | Get a system-defined color. |
| [getMediumTurquoise](#getmediumturquoise)() | Get a system-defined color. |
| [getMediumVioletRed](#getmediumvioletred)() | Get a system-defined color. |
| [getMidnightBlue](#getmidnightblue)() | Get a system-defined color. |
| [getMintCream](#getmintcream)() | Get a system-defined color. |
| [getMistyRose](#getmistyrose)() | Get a system-defined color. |
| [getMoccasin](#getmoccasin)() | Get a system-defined color. |
| [getNavajoWhite](#getnavajowhite)() | Get a system-defined color. |
| [getNavy](#getnavy)() | Get a system-defined color. |
| [getOldLace](#getoldlace)() | Get a system-defined color. |
| [getOlive](#getolive)() | Get a system-defined color. |
| [getOliveDrab](#getolivedrab)() | Get a system-defined color. |
| [getOrange](#getorange)() | Get a system-defined color. |
| [getOrangeRed](#getorangered)() | Get a system-defined color. |
| [getOrchid](#getorchid)() | Get a system-defined color. |
| [getPaleGoldenrod](#getpalegoldenrod)() | Get a system-defined color. |
| [getPaleGreen](#getpalegreen)() | Get a system-defined color. |
| [getPaleTurquoise](#getpaleturquoise)() | Get a system-defined color. |
| [getPaleVioletRed](#getpalevioletred)() | Get a system-defined color. |
| [getPapayaWhip](#getpapayawhip)() | Get a system-defined color. |
| [getPeachPuff](#getpeachpuff)() | Get a system-defined color. |
| [getPeru](#getperu)() | Get a system-defined color. |
| [getPink](#getpink)() | Get a system-defined color. |
| [getPlum](#getplum)() | Get a system-defined color. |
| [getPowderBlue](#getpowderblue)() | Get a system-defined color. |
| [getPurple](#getpurple)() | Get a system-defined color. |
| [getR](#getr)() | Gets the red component value of this Color object. |
| [getRed](#getred)() | Get a system-defined color. |
| [getRosyBrown](#getrosybrown)() | Get a system-defined color. |
| [getRoyalBlue](#getroyalblue)() | Get a system-defined color. |
| [getSaddleBrown](#getsaddlebrown)() | Get a system-defined color. |
| [getSalmon](#getsalmon)() | Get a system-defined color. |
| [getSandyBrown](#getsandybrown)() | Get a system-defined color. |
| [getSeaGreen](#getseagreen)() | Get a system-defined color. |
| [getSeaShell](#getseashell)() | Get a system-defined color. |
| [getSienna](#getsienna)() | Get a system-defined color. |
| [getSilver](#getsilver)() | Get a system-defined color. |
| [getSkyBlue](#getskyblue)() | Get a system-defined color. |
| [getSlateBlue](#getslateblue)() | Get a system-defined color. |
| [getSlateGray](#getslategray)() | Get a system-defined color. |
| [getSnow](#getsnow)() | Get a system-defined color. |
| [getSpringGreen](#getspringgreen)() | Get a system-defined color. |
| [getSteelBlue](#getsteelblue)() | Get a system-defined color. |
| [getTan](#gettan)() | Get a system-defined color. |
| [getTeal](#getteal)() | Get a system-defined color. |
| [getThistle](#getthistle)() | Get a system-defined color. |
| [getTomato](#gettomato)() | Get a system-defined color. |
| [getTransparent](#gettransparent)() | Get a system-defined color. |
| [getTurquoise](#getturquoise)() | Get a system-defined color. |
| [getViolet](#getviolet)() | Get a system-defined color. |
| [getWheat](#getwheat)() | Get a system-defined color. |
| [getWhite](#getwhite)() | Get a system-defined color. |
| [getWhiteSmoke](#getwhitesmoke)() | Get a system-defined color. |
| [getYellow](#getyellow)() | Get a system-defined color. |
| [getYellowGreen](#getyellowgreen)() | Get a system-defined color. |
| [hashCode](#hashcode)() | Returns a hash code for this Color object. |
| [isEmpty](#isempty)() | Specifies whether this Color object is uninitialized. |
| [toArgb](#toargb)() | Gets the 32-bit ARGB value of this Color object. |

### Color() {#constructor}

Initializes a new instance of the Color class.

### equals(Any) {#equals}

Tests whether the specified object is a Color object and is equivalent to this object.

```python
def equals(self, obj : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Any | The object to test. |

**Returns:** true if obj is a Color object and equivalent to this Color object; otherwise, false.

### fromArgb(int) {#fromargb}

Creates a Color object from a 32-bit ARGB value.

```python
def fromArgb(self, argb : int) -> Color
```

| Parameter | Type | Description |
| --- | --- | --- |
| argb | int | A value specifying the 32-bit ARGB value. |

**Returns:** The Color object that this method creates.

### fromArgb(int, int, int) {#fromargb_1}

Creates a Color object from the specified 8-bit color values (red, green, and blue). The alpha value is implicitly 255 (fully opaque). Although this method allows a 32-bit value to be passed for each color component, the value of each component is limited to 8 bits.

```python
def fromArgb(self, red : int, green : int, blue : int) -> Color
```

| Parameter | Type | Description |
| --- | --- | --- |
| red | int | The red component value for the new Color object. Valid values are 0 through 255. |
| green | int | The green component value for the new Color object. Valid values are 0 through 255. |
| blue | int | The blue component value for the new Color object. Valid values are 0 through 255. |

**Returns:** The Color object that this method creates.

### fromArgb(int, int, int, int) {#fromargb_2}

Creates a Color object from the four ARGB component (alpha,red, green, and blue) values. Although this method allows a 32-bit value to be passed for each component, the value of each component is limited to 8 bits.

```python
def fromArgb(self, alpha : int, red : int, green : int, blue : int) -> Color
```

| Parameter | Type | Description |
| --- | --- | --- |
| alpha | int | The alpha component. Valid values are 0 through 255. |
| red | int | The red component. Valid values are 0 through 255. |
| green | int | The green component. Valid values are 0 through 255. |
| blue | int | The blue component. Valid values are 0 through 255. |

**Returns:** The Color object that this method creates.

### getA() {#geta}

Gets the alpha component value of this Color object.

```python
def getA(self) -> int
```

**Returns:** int

### getAliceBlue() {#getaliceblue}

Get a system-defined color.

```python
def getAliceBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getAntiqueWhite() {#getantiquewhite}

Get a system-defined color.

```python
def getAntiqueWhite(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getAqua() {#getaqua}

Get a system-defined color.

```python
def getAqua(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getAquamarine() {#getaquamarine}

Get a system-defined color.

```python
def getAquamarine(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getAzure() {#getazure}

Get a system-defined color.

```python
def getAzure(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getB() {#getb}

Gets the blue component value of this Color object.

```python
def getB(self) -> int
```

**Returns:** int

### getBeige() {#getbeige}

Get a system-defined color.

```python
def getBeige(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getBisque() {#getbisque}

Get a system-defined color.

```python
def getBisque(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getBlack() {#getblack}

Get a system-defined color.

```python
def getBlack(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getBlanchedAlmond() {#getblanchedalmond}

Get a system-defined color.

```python
def getBlanchedAlmond(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getBlue() {#getblue}

Get a system-defined color.

```python
def getBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getBlueViolet() {#getblueviolet}

Get a system-defined color.

```python
def getBlueViolet(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getBrown() {#getbrown}

Get a system-defined color.

```python
def getBrown(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getBurlyWood() {#getburlywood}

Get a system-defined color.

```python
def getBurlyWood(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getCadetBlue() {#getcadetblue}

Get a system-defined color.

```python
def getCadetBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getChartreuse() {#getchartreuse}

Get a system-defined color.

```python
def getChartreuse(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getChocolate() {#getchocolate}

Get a system-defined color.

```python
def getChocolate(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getCoral() {#getcoral}

Get a system-defined color.

```python
def getCoral(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getCornflowerBlue() {#getcornflowerblue}

Get a system-defined color.

```python
def getCornflowerBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getCornsilk() {#getcornsilk}

Get a system-defined color.

```python
def getCornsilk(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getCrimson() {#getcrimson}

Get a system-defined color.

```python
def getCrimson(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getCyan() {#getcyan}

Get a system-defined color.

```python
def getCyan(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkBlue() {#getdarkblue}

Get a system-defined color.

```python
def getDarkBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkCyan() {#getdarkcyan}

Get a system-defined color.

```python
def getDarkCyan(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkGoldenrod() {#getdarkgoldenrod}

Get a system-defined color.

```python
def getDarkGoldenrod(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkGray() {#getdarkgray}

Get a system-defined color.

```python
def getDarkGray(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkGreen() {#getdarkgreen}

Get a system-defined color.

```python
def getDarkGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkKhaki() {#getdarkkhaki}

Get a system-defined color.

```python
def getDarkKhaki(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkMagenta() {#getdarkmagenta}

Get a system-defined color.

```python
def getDarkMagenta(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkOliveGreen() {#getdarkolivegreen}

Get a system-defined color.

```python
def getDarkOliveGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkOrange() {#getdarkorange}

Get a system-defined color.

```python
def getDarkOrange(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkOrchid() {#getdarkorchid}

Get a system-defined color.

```python
def getDarkOrchid(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkRed() {#getdarkred}

Get a system-defined color.

```python
def getDarkRed(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkSalmon() {#getdarksalmon}

Get a system-defined color.

```python
def getDarkSalmon(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkSeaGreen() {#getdarkseagreen}

Get a system-defined color.

```python
def getDarkSeaGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkSlateBlue() {#getdarkslateblue}

Get a system-defined color.

```python
def getDarkSlateBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkSlateGray() {#getdarkslategray}

Get a system-defined color.

```python
def getDarkSlateGray(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkTurquoise() {#getdarkturquoise}

Get a system-defined color.

```python
def getDarkTurquoise(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDarkViolet() {#getdarkviolet}

Get a system-defined color.

```python
def getDarkViolet(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDeepPink() {#getdeeppink}

Get a system-defined color.

```python
def getDeepPink(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDeepSkyBlue() {#getdeepskyblue}

Get a system-defined color.

```python
def getDeepSkyBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDimGray() {#getdimgray}

Get a system-defined color.

```python
def getDimGray(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getDodgerBlue() {#getdodgerblue}

Get a system-defined color.

```python
def getDodgerBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getEmpty() {#getempty}

Get a system-defined empty color.

```python
def getEmpty(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getFirebrick() {#getfirebrick}

Get a system-defined color.

```python
def getFirebrick(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getFloralWhite() {#getfloralwhite}

Get a system-defined color.

```python
def getFloralWhite(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getForestGreen() {#getforestgreen}

Get a system-defined color.

```python
def getForestGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getFuchsia() {#getfuchsia}

Get a system-defined color.

```python
def getFuchsia(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getG() {#getg}

Gets the green component value of this Color object.

```python
def getG(self) -> int
```

**Returns:** int

### getGainsboro() {#getgainsboro}

Get a system-defined color.

```python
def getGainsboro(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getGhostWhite() {#getghostwhite}

Get a system-defined color.

```python
def getGhostWhite(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getGold() {#getgold}

Get a system-defined color.

```python
def getGold(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getGoldenrod() {#getgoldenrod}

Get a system-defined color.

```python
def getGoldenrod(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getGray() {#getgray}

Get a system-defined color.

```python
def getGray(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getGreen() {#getgreen}

Get a system-defined color.

```python
def getGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getGreenYellow() {#getgreenyellow}

Get a system-defined color.

```python
def getGreenYellow(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getHoneydew() {#gethoneydew}

Get a system-defined color.

```python
def getHoneydew(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getHotPink() {#gethotpink}

Get a system-defined color.

```python
def getHotPink(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getIndianRed() {#getindianred}

Get a system-defined color.

```python
def getIndianRed(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getIndigo() {#getindigo}

Get a system-defined color.

```python
def getIndigo(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getIvory() {#getivory}

Get a system-defined color.

```python
def getIvory(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getKhaki() {#getkhaki}

Get a system-defined color.

```python
def getKhaki(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLavender() {#getlavender}

Get a system-defined color.

```python
def getLavender(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLavenderBlush() {#getlavenderblush}

Get a system-defined color.

```python
def getLavenderBlush(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLawnGreen() {#getlawngreen}

Get a system-defined color.

```python
def getLawnGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLemonChiffon() {#getlemonchiffon}

Get a system-defined color.

```python
def getLemonChiffon(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightBlue() {#getlightblue}

Get a system-defined color.

```python
def getLightBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightCoral() {#getlightcoral}

Get a system-defined color.

```python
def getLightCoral(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightCyan() {#getlightcyan}

Get a system-defined color.

```python
def getLightCyan(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightGoldenrodYellow() {#getlightgoldenrodyellow}

Get a system-defined color.

```python
def getLightGoldenrodYellow(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightGray() {#getlightgray}

Get a system-defined color.

```python
def getLightGray(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightGreen() {#getlightgreen}

Get a system-defined color.

```python
def getLightGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightPink() {#getlightpink}

Get a system-defined color.

```python
def getLightPink(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightSalmon() {#getlightsalmon}

Get a system-defined color.

```python
def getLightSalmon(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightSeaGreen() {#getlightseagreen}

Get a system-defined color.

```python
def getLightSeaGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightSkyBlue() {#getlightskyblue}

Get a system-defined color.

```python
def getLightSkyBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightSlateGray() {#getlightslategray}

Get a system-defined color.

```python
def getLightSlateGray(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightSteelBlue() {#getlightsteelblue}

Get a system-defined color.

```python
def getLightSteelBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLightYellow() {#getlightyellow}

Get a system-defined color.

```python
def getLightYellow(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLime() {#getlime}

Get a system-defined color.

```python
def getLime(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLimeGreen() {#getlimegreen}

Get a system-defined color.

```python
def getLimeGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getLinen() {#getlinen}

Get a system-defined color.

```python
def getLinen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMagenta() {#getmagenta}

Get a system-defined color.

```python
def getMagenta(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMaroon() {#getmaroon}

Get a system-defined color.

```python
def getMaroon(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMediumAquamarine() {#getmediumaquamarine}

Get a system-defined color.

```python
def getMediumAquamarine(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMediumBlue() {#getmediumblue}

Get a system-defined color.

```python
def getMediumBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMediumOrchid() {#getmediumorchid}

Get a system-defined color.

```python
def getMediumOrchid(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMediumPurple() {#getmediumpurple}

Get a system-defined color.

```python
def getMediumPurple(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMediumSeaGreen() {#getmediumseagreen}

Get a system-defined color.

```python
def getMediumSeaGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMediumSlateBlue() {#getmediumslateblue}

Get a system-defined color.

```python
def getMediumSlateBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMediumSpringGreen() {#getmediumspringgreen}

Get a system-defined color.

```python
def getMediumSpringGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMediumTurquoise() {#getmediumturquoise}

Get a system-defined color.

```python
def getMediumTurquoise(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMediumVioletRed() {#getmediumvioletred}

Get a system-defined color.

```python
def getMediumVioletRed(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMidnightBlue() {#getmidnightblue}

Get a system-defined color.

```python
def getMidnightBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMintCream() {#getmintcream}

Get a system-defined color.

```python
def getMintCream(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMistyRose() {#getmistyrose}

Get a system-defined color.

```python
def getMistyRose(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getMoccasin() {#getmoccasin}

Get a system-defined color.

```python
def getMoccasin(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getNavajoWhite() {#getnavajowhite}

Get a system-defined color.

```python
def getNavajoWhite(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getNavy() {#getnavy}

Get a system-defined color.

```python
def getNavy(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getOldLace() {#getoldlace}

Get a system-defined color.

```python
def getOldLace(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getOlive() {#getolive}

Get a system-defined color.

```python
def getOlive(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getOliveDrab() {#getolivedrab}

Get a system-defined color.

```python
def getOliveDrab(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getOrange() {#getorange}

Get a system-defined color.

```python
def getOrange(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getOrangeRed() {#getorangered}

Get a system-defined color.

```python
def getOrangeRed(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getOrchid() {#getorchid}

Get a system-defined color.

```python
def getOrchid(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getPaleGoldenrod() {#getpalegoldenrod}

Get a system-defined color.

```python
def getPaleGoldenrod(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getPaleGreen() {#getpalegreen}

Get a system-defined color.

```python
def getPaleGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getPaleTurquoise() {#getpaleturquoise}

Get a system-defined color.

```python
def getPaleTurquoise(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getPaleVioletRed() {#getpalevioletred}

Get a system-defined color.

```python
def getPaleVioletRed(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getPapayaWhip() {#getpapayawhip}

Get a system-defined color.

```python
def getPapayaWhip(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getPeachPuff() {#getpeachpuff}

Get a system-defined color.

```python
def getPeachPuff(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getPeru() {#getperu}

Get a system-defined color.

```python
def getPeru(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getPink() {#getpink}

Get a system-defined color.

```python
def getPink(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getPlum() {#getplum}

Get a system-defined color.

```python
def getPlum(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getPowderBlue() {#getpowderblue}

Get a system-defined color.

```python
def getPowderBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getPurple() {#getpurple}

Get a system-defined color.

```python
def getPurple(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getR() {#getr}

Gets the red component value of this Color object.

```python
def getR(self) -> int
```

**Returns:** int

### getRed() {#getred}

Get a system-defined color.

```python
def getRed(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getRosyBrown() {#getrosybrown}

Get a system-defined color.

```python
def getRosyBrown(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getRoyalBlue() {#getroyalblue}

Get a system-defined color.

```python
def getRoyalBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSaddleBrown() {#getsaddlebrown}

Get a system-defined color.

```python
def getSaddleBrown(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSalmon() {#getsalmon}

Get a system-defined color.

```python
def getSalmon(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSandyBrown() {#getsandybrown}

Get a system-defined color.

```python
def getSandyBrown(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSeaGreen() {#getseagreen}

Get a system-defined color.

```python
def getSeaGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSeaShell() {#getseashell}

Get a system-defined color.

```python
def getSeaShell(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSienna() {#getsienna}

Get a system-defined color.

```python
def getSienna(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSilver() {#getsilver}

Get a system-defined color.

```python
def getSilver(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSkyBlue() {#getskyblue}

Get a system-defined color.

```python
def getSkyBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSlateBlue() {#getslateblue}

Get a system-defined color.

```python
def getSlateBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSlateGray() {#getslategray}

Get a system-defined color.

```python
def getSlateGray(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSnow() {#getsnow}

Get a system-defined color.

```python
def getSnow(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSpringGreen() {#getspringgreen}

Get a system-defined color.

```python
def getSpringGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getSteelBlue() {#getsteelblue}

Get a system-defined color.

```python
def getSteelBlue(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getTan() {#gettan}

Get a system-defined color.

```python
def getTan(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getTeal() {#getteal}

Get a system-defined color.

```python
def getTeal(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getThistle() {#getthistle}

Get a system-defined color.

```python
def getThistle(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getTomato() {#gettomato}

Get a system-defined color.

```python
def getTomato(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getTransparent() {#gettransparent}

Get a system-defined color.

```python
def getTransparent(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getTurquoise() {#getturquoise}

Get a system-defined color.

```python
def getTurquoise(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getViolet() {#getviolet}

Get a system-defined color.

```python
def getViolet(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getWheat() {#getwheat}

Get a system-defined color.

```python
def getWheat(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getWhite() {#getwhite}

Get a system-defined color.

```python
def getWhite(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getWhiteSmoke() {#getwhitesmoke}

Get a system-defined color.

```python
def getWhiteSmoke(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getYellow() {#getyellow}

Get a system-defined color.

```python
def getYellow(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getYellowGreen() {#getyellowgreen}

Get a system-defined color.

```python
def getYellowGreen(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### hashCode() {#hashcode}

Returns a hash code for this Color object.

```python
def hashCode(self) -> int
```

**Returns:** int

### isEmpty() {#isempty}

Specifies whether this Color object is uninitialized.

```python
def isEmpty(self) -> bool
```

**Returns:** bool

### toArgb() {#toargb}

Gets the 32-bit ARGB value of this Color object.

```python
def toArgb(self) -> int
```

**Returns:** int

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

