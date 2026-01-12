# class `RDPDFPageContent` {#interfaceRDPDFPageContent}

```
class RDPDFPageContent
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_PAGECONTENT`](#PDFIOS_8h_1a65016d5e9d8accd51c79ff5f3c10bbea)` `[`handle`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a634c80df1d855fcee9d72faff227c73d) | 
`public virtual id `[`init`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a063aefe01a049939b56797f64da688b7)`()` | create page content object
`public virtual void `[`gsSave`](RDPDFPageContent.md#interfaceRDPDFPageContent_1acab29219546cc15c492a2db43e59815b)`()` | save current graphic state
`public virtual void `[`gsRestore`](RDPDFPageContent.md#interfaceRDPDFPageContent_1ae5be584f3696e811eb9a6f84107983b0)`()` | restore graphic state
`public virtual void `[`gsSet:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a4064a309f395c5b8e26ef2511bfd4f72)`(`[`PDF_PAGE_GSTATE`](#PDFIOS_8h_1ac134312291cce8f04c3f1557fe69017b)` gs)` | set graphic state, like alpha values.
`public virtual void `[`gsCatMatrix:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1aced1170948a66ab054253215b9796d8f)`(`[`RDPDFMatrix`](RDPDFMatrix.md)` * mat)` | concat current matrix
`public virtual void `[`textBegin`](RDPDFPageContent.md#interfaceRDPDFPageContent_1ab345686df18c6db7d606362825be2991)`()` | text section begin
`public virtual void `[`textEnd`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a806faedc21ad9ab32556213a7acc0f1f)`()` | text section end
`public virtual void `[`drawImage:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a8f27b25d05d3116ba810a70422e6e826)`(`[`PDF_PAGE_IMAGE`](#PDFIOS_8h_1a9968933247f14d1118f3918c60fc5f39)` img)` | draw an image
`public virtual void `[`drawForm:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a133a7c3033f81e96279e7add2b5bb464)`(`[`PDF_PAGE_FORM`](#PDFIOS_8h_1afa77239988edb4636c10c0e3b7043a6e)` form)` | PDF operator: show form.
`public virtual void `[`drawText:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a2824a0328f5102f04492d1a7db4f1328)`(NSString * text)` | draw text
`public virtual int `[`drawText:text:align:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a4fd588d1e04b97dd3f3d9383162aaf42)`(NSString *,int,float width)` | show text with special width
`public virtual `[`PDF_TEXT_RET`](#PDFObjc_8h_1af313d53c207a6f21070e1e52e8c8f732)` `[`drawText:text:align:width:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a1560051f209763b397b43b84d57b7d6e)`(NSString *,int,float,int max_lines)` | show text with special width and max line count.
`public virtual void `[`strokePath:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a5cea645ac987dd958f955288ac1f27c1)`(`[`RDPDFPath`](RDPDFPath.md)` * path)` | stroke the path
`public virtual void `[`fillPath:path:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a874fdb3cbe44e937a5397c54f67a5282)`(`[`RDPDFPath`](RDPDFPath.md)` *,bool winding)` | fill the path
`public virtual void `[`clipPath:path:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a561485326be6ff07408de83a2fd8056b)`(`[`RDPDFPath`](RDPDFPath.md)` *,bool winding)` | set the path to clip
`public virtual void `[`setFillColor:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a9abdc2261002c1b488d571139413ad1c)`(int color)` | set fill color
`public virtual void `[`setStrokeColor:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a32a5c4c82679bd4ae575cf8e03fbe958)`(int color)` | set stroke color
`public virtual void `[`setStrokeCap:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a391f4eedfa30227923972c8c4fe64b96)`(int cap)` | PDF operator: set line cap.
`public virtual void `[`setStrokeJoin:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a4f0e239fec205493b2edf8e2958bcee5)`(int join)` | PDF operator: set line join.
`public virtual void `[`setStrokeWidth:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a7824e7928774cb749be268b1ee085465)`(float w)` | PDF operator: set line width.
`public virtual void `[`setStrokeMiter:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1ada6a599df637902bd501a90189d95335)`(float miter)` | PDF operator: set miter limit.
`public virtual void `[`setStrokeDash:dash:dash_cnt:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a709ab5abcc633a405526692af4be686c)`(const float *,int,float phase)` | set stroke dash of square/circle/ink/line/ploygon/polyline/free text/text field annotation.
`public virtual void `[`textSetCharSpace:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a49893fd4ffe336dc1f7208ed0068ed16)`(float space)` | PDF operator: set char space(extra space between chars).
`public virtual void `[`textSetWordSpace:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a7e47163920e77a1e67fbe8f39091f3c0)`(float space)` | PDF operator: set word space(extra space between words spit by blank char ' ' ).
`public virtual void `[`textSetLeading:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1ae84498f20411b2e8d56d0feaacbd3a87)`(float leading)` | PDF operator: set text leading, height between 2 text lines.
`public virtual void `[`textSetRise:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a6f7f4ea95d718b7568e018a2f0d695b5)`(float rise)` | PDF operator: set text rise.
`public virtual void `[`textSetHScale:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1ad791c9877ce308dd39fa1495df2278e4)`(int scale)` | PDF operator: set horizon scale for chars.
`public virtual void `[`textNextLine`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a730972d70f718d751542ad66dfe69cf5)`()` | PDF operator: new a text line.
`public virtual void `[`textMove:x:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1ab21f9a075f5d37fe258a1424018b4f73)`(float,float y)` | PDF operator: move text position relative to previous line.
`public virtual void `[`textSetFont:font:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a5e0bc88477f2e0a5769b3cd3d169fb0f)`(`[`PDF_PAGE_FONT`](#PDFIOS_8h_1a6b7a0c68465fa16be729a34c59036832)`,float size)` | set text font
`public virtual void `[`textSetRenderMode:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1afa3d75218c9f7b4fb1dfd691d830e113)`(int mode)` | PDF operator: set text render mode.
`protected `[`PDF_PAGECONTENT`](#PDFIOS_8h_1a65016d5e9d8accd51c79ff5f3c10bbea)` `[`m_handle`](RDPDFPageContent.md#interfaceRDPDFPageContent_1aeb479e7214a0fbb7c221a93e8222c820) | 

## Members

#### `{property} `[`PDF_PAGECONTENT`](#PDFIOS_8h_1a65016d5e9d8accd51c79ff5f3c10bbea)` `[`handle`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a634c80df1d855fcee9d72faff227c73d) {#interfaceRDPDFPageContent_1a634c80df1d855fcee9d72faff227c73d}

#### `public virtual id `[`init`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a063aefe01a049939b56797f64da688b7)`()` {#interfaceRDPDFPageContent_1a063aefe01a049939b56797f64da688b7}

create page content object

#### `public virtual void `[`gsSave`](RDPDFPageContent.md#interfaceRDPDFPageContent_1acab29219546cc15c492a2db43e59815b)`()` {#interfaceRDPDFPageContent_1acab29219546cc15c492a2db43e59815b}

save current graphic state

#### `public virtual void `[`gsRestore`](RDPDFPageContent.md#interfaceRDPDFPageContent_1ae5be584f3696e811eb9a6f84107983b0)`()` {#interfaceRDPDFPageContent_1ae5be584f3696e811eb9a6f84107983b0}

restore graphic state

#### `public virtual void `[`gsSet:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a4064a309f395c5b8e26ef2511bfd4f72)`(`[`PDF_PAGE_GSTATE`](#PDFIOS_8h_1ac134312291cce8f04c3f1557fe69017b)` gs)` {#interfaceRDPDFPageContent_1a4064a309f395c5b8e26ef2511bfd4f72}

set graphic state, like alpha values.

#### `public virtual void `[`gsCatMatrix:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1aced1170948a66ab054253215b9796d8f)`(`[`RDPDFMatrix`](RDPDFMatrix.md)` * mat)` {#interfaceRDPDFPageContent_1aced1170948a66ab054253215b9796d8f}

concat current matrix

#### `public virtual void `[`textBegin`](RDPDFPageContent.md#interfaceRDPDFPageContent_1ab345686df18c6db7d606362825be2991)`()` {#interfaceRDPDFPageContent_1ab345686df18c6db7d606362825be2991}

text section begin

#### `public virtual void `[`textEnd`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a806faedc21ad9ab32556213a7acc0f1f)`()` {#interfaceRDPDFPageContent_1a806faedc21ad9ab32556213a7acc0f1f}

text section end

#### `public virtual void `[`drawImage:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a8f27b25d05d3116ba810a70422e6e826)`(`[`PDF_PAGE_IMAGE`](#PDFIOS_8h_1a9968933247f14d1118f3918c60fc5f39)` img)` {#interfaceRDPDFPageContent_1a8f27b25d05d3116ba810a70422e6e826}

draw an image

#### Parameters
* `img` image object returned from RDPDFPage.newImageXXX.

#### `public virtual void `[`drawForm:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a133a7c3033f81e96279e7add2b5bb464)`(`[`PDF_PAGE_FORM`](#PDFIOS_8h_1afa77239988edb4636c10c0e3b7043a6e)` form)` {#interfaceRDPDFPageContent_1a133a7c3033f81e96279e7add2b5bb464}

PDF operator: show form.

#### Parameters
* `frm` Form object created by RDPDFPage.addResForm()

#### `public virtual void `[`drawText:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a2824a0328f5102f04492d1a7db4f1328)`(NSString * text)` {#interfaceRDPDFPageContent_1a2824a0328f5102f04492d1a7db4f1328}

draw text

#### Parameters
* `text` text to draw

#### `public virtual int `[`drawText:text:align:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a4fd588d1e04b97dd3f3d9383162aaf42)`(NSString *,int,float width)` {#interfaceRDPDFPageContent_1a4fd588d1e04b97dd3f3d9383162aaf42}

show text with special width

#### Parameters
* `text` text to show. 

* `align` 0:left, 1: middle, 2:right 

* `width` bounding width to draw text 

#### Returns
line count of this text drawing.

#### `public virtual `[`PDF_TEXT_RET`](#PDFObjc_8h_1af313d53c207a6f21070e1e52e8c8f732)` `[`drawText:text:align:width:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a1560051f209763b397b43b84d57b7d6e)`(NSString *,int,float,int max_lines)` {#interfaceRDPDFPageContent_1a1560051f209763b397b43b84d57b7d6e}

show text with special width and max line count.

#### Parameters
* `text` text to show. 

* `align` 0:left, 1: middle, 2:right 

* `width` bounding width to draw text 

* `max_lines` max line count of this drawing 

#### Returns
2 element as [count of unicodes have drawn, line count have drawn].

#### `public virtual void `[`strokePath:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a5cea645ac987dd958f955288ac1f27c1)`(`[`RDPDFPath`](RDPDFPath.md)` * path)` {#interfaceRDPDFPageContent_1a5cea645ac987dd958f955288ac1f27c1}

stroke the path

#### Parameters
* `path` path to stroke

#### `public virtual void `[`fillPath:path:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a874fdb3cbe44e937a5397c54f67a5282)`(`[`RDPDFPath`](RDPDFPath.md)` *,bool winding)` {#interfaceRDPDFPageContent_1a874fdb3cbe44e937a5397c54f67a5282}

fill the path

#### Parameters
* `path` path to fill 

* `winding` true if use winding rule, or even-odd rule.

#### `public virtual void `[`clipPath:path:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a561485326be6ff07408de83a2fd8056b)`(`[`RDPDFPath`](RDPDFPath.md)` *,bool winding)` {#interfaceRDPDFPageContent_1a561485326be6ff07408de83a2fd8056b}

set the path to clip

#### Parameters
* `path` path to clip 

* `winding` true if use winding rule, or even-odd rule.

#### `public virtual void `[`setFillColor:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a9abdc2261002c1b488d571139413ad1c)`(int color)` {#interfaceRDPDFPageContent_1a9abdc2261002c1b488d571139413ad1c}

set fill color

#### Parameters
* `color` formatted as 0xRRGGBB

#### `public virtual void `[`setStrokeColor:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a32a5c4c82679bd4ae575cf8e03fbe958)`(int color)` {#interfaceRDPDFPageContent_1a32a5c4c82679bd4ae575cf8e03fbe958}

set stroke color

#### Parameters
* `color` formatted as 0xRRGGBB

#### `public virtual void `[`setStrokeCap:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a391f4eedfa30227923972c8c4fe64b96)`(int cap)` {#interfaceRDPDFPageContent_1a391f4eedfa30227923972c8c4fe64b96}

PDF operator: set line cap.

#### Parameters
* `cap` 0:butt, 1:round: 2:square

#### `public virtual void `[`setStrokeJoin:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a4f0e239fec205493b2edf8e2958bcee5)`(int join)` {#interfaceRDPDFPageContent_1a4f0e239fec205493b2edf8e2958bcee5}

PDF operator: set line join.

#### Parameters
* `join` 0:miter, 1:round, 2:bevel

#### `public virtual void `[`setStrokeWidth:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a7824e7928774cb749be268b1ee085465)`(float w)` {#interfaceRDPDFPageContent_1a7824e7928774cb749be268b1ee085465}

PDF operator: set line width.

#### Parameters
* `w` line width in PDF coordinate

#### `public virtual void `[`setStrokeMiter:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1ada6a599df637902bd501a90189d95335)`(float miter)` {#interfaceRDPDFPageContent_1ada6a599df637902bd501a90189d95335}

PDF operator: set miter limit.

#### Parameters
* `miter` miter limit.

#### `public virtual void `[`setStrokeDash:dash:dash_cnt:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a709ab5abcc633a405526692af4be686c)`(const float *,int,float phase)` {#interfaceRDPDFPageContent_1a709ab5abcc633a405526692af4be686c}

set stroke dash of square/circle/ink/line/ploygon/polyline/free text/text field annotation.

for free text or text field annotation: dash of edit-box border you need render page again to show modified annotation. this method require professional or premium license 
#### Parameters
* `page` returned from Document_getPage 

* `annot` annotation object returned from Page_getAnnot or Page_getAnnotFromPoint 

* `dash` stroke dash array units. 

* `cnt` stroke dash array length. 

#### Returns
true or false

#### `public virtual void `[`textSetCharSpace:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a49893fd4ffe336dc1f7208ed0068ed16)`(float space)` {#interfaceRDPDFPageContent_1a49893fd4ffe336dc1f7208ed0068ed16}

PDF operator: set char space(extra space between chars).

#### Parameters
* `space` char space

#### `public virtual void `[`textSetWordSpace:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a7e47163920e77a1e67fbe8f39091f3c0)`(float space)` {#interfaceRDPDFPageContent_1a7e47163920e77a1e67fbe8f39091f3c0}

PDF operator: set word space(extra space between words spit by blank char ' ' ).

#### Parameters
* `space` word space.

#### `public virtual void `[`textSetLeading:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1ae84498f20411b2e8d56d0feaacbd3a87)`(float leading)` {#interfaceRDPDFPageContent_1ae84498f20411b2e8d56d0feaacbd3a87}

PDF operator: set text leading, height between 2 text lines.

#### Parameters
* `leading` leading in PDF coordinate

#### `public virtual void `[`textSetRise:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a6f7f4ea95d718b7568e018a2f0d695b5)`(float rise)` {#interfaceRDPDFPageContent_1a6f7f4ea95d718b7568e018a2f0d695b5}

PDF operator: set text rise.

#### Parameters
* `rise` rise value

#### `public virtual void `[`textSetHScale:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1ad791c9877ce308dd39fa1495df2278e4)`(int scale)` {#interfaceRDPDFPageContent_1ad791c9877ce308dd39fa1495df2278e4}

PDF operator: set horizon scale for chars.

#### Parameters
* `scale` 100 means scale value 1.0f

#### `public virtual void `[`textNextLine`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a730972d70f718d751542ad66dfe69cf5)`()` {#interfaceRDPDFPageContent_1a730972d70f718d751542ad66dfe69cf5}

PDF operator: new a text line.

#### `public virtual void `[`textMove:x:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1ab21f9a075f5d37fe258a1424018b4f73)`(float,float y)` {#interfaceRDPDFPageContent_1ab21f9a075f5d37fe258a1424018b4f73}

PDF operator: move text position relative to previous line.

#### Parameters
* `x` in PDF coordinate add to previous line position 

* `y` in PDF coordinate add to previous line position

#### `public virtual void `[`textSetFont:font:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1a5e0bc88477f2e0a5769b3cd3d169fb0f)`(`[`PDF_PAGE_FONT`](#PDFIOS_8h_1a6b7a0c68465fa16be729a34c59036832)`,float size)` {#interfaceRDPDFPageContent_1a5e0bc88477f2e0a5769b3cd3d169fb0f}

set text font

#### Parameters
* `font` ResFont object created by Page.AddResFont() 

* `size` text size in PDF coordinate.

#### `public virtual void `[`textSetRenderMode:`](RDPDFPageContent.md#interfaceRDPDFPageContent_1afa3d75218c9f7b4fb1dfd691d830e113)`(int mode)` {#interfaceRDPDFPageContent_1afa3d75218c9f7b4fb1dfd691d830e113}

PDF operator: set text render mode.

#### Parameters
* `mode` values as below: 0: filling 1: stroke 2: fill and stroke 3: do nothing 4: fill and set clip path 5: stroke and set clip path 6: fill/stroke/clip 7: set clip path.

#### `protected `[`PDF_PAGECONTENT`](#PDFIOS_8h_1a65016d5e9d8accd51c79ff5f3c10bbea)` `[`m_handle`](RDPDFPageContent.md#interfaceRDPDFPageContent_1aeb479e7214a0fbb7c221a93e8222c820) {#interfaceRDPDFPageContent_1aeb479e7214a0fbb7c221a93e8222c820}

