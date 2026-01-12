# class `RDPDFPage` {#interfaceRDPDFPage}

```
class RDPDFPage
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_PAGE`](#PDFIOS_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`handle`](RDPDFPage.md#interfaceRDPDFPage_1a9ec9af15524c4cf909a50acad26825fa) | 
`public virtual id `[`init:`](RDPDFPage.md#interfaceRDPDFPage_1abe2acc1417b69d57a0814d4841f426ae)`(`[`PDF_PAGE`](#PDFIOS_8h_1ae2c24a0461fe31c64fff6033b43b3222)` hand)` | create [RDPDFPage](RDPDFPage.md) object, this method is not supplied for developers, but invoked inner.
`public virtual `[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceGetRef`](RDPDFPage.md#interfaceRDPDFPage_1ad2bb5c69dd6c92520186f4baeadbf5ed)`()` | advanced function to get reference of annotation object.
`public virtual void `[`advanceReload`](RDPDFPage.md#interfaceRDPDFPage_1abfbe4f816f341f1289e5e581c23a0a32)`()` | advanced function to reload annotation object, after advanced methods update annotation object data.
`public virtual bool `[`importAnnot:rect:dat:`](RDPDFPage.md#interfaceRDPDFPage_1a232c257806928f0a840babe7c5449b0c)`(const `[`PDF_RECT`](PDF_RECT.md)` *,const unsigned char *,int dat_len)` | annotation from memory(byte array) a premium license is required for this method.
`public virtual bool `[`renderThumb:`](RDPDFPage.md#interfaceRDPDFPage_1a41ad56e81c854dae7411c886668820d5)`(`[`RDPDFDIB`](RDPDFDIB.md)` * dib)` | render thumb image to dib object.
`public virtual void `[`renderPrepare:`](RDPDFPage.md#interfaceRDPDFPage_1a722d47843bd4a8d1253df320690bb85f)`(`[`RDPDFDIB`](RDPDFDIB.md)` * dib)` | prepare to render, this method just erase DIB to white.
`public virtual bool `[`render:dib:mat:`](RDPDFPage.md#interfaceRDPDFPage_1a7f07904968c724c31797565a45c20b52)`(`[`RDPDFDIB`](RDPDFDIB.md)` *,`[`RDPDFMatrix`](RDPDFMatrix.md)` *,int quality)` | render page to dib object.
`public virtual void `[`renderCancel`](RDPDFPage.md#interfaceRDPDFPage_1adbe96f2929d904398355d7aa71eb2445)`()` | set page status to cancelled and cancel render function.
`public virtual bool `[`renderIsFinished`](RDPDFPage.md#interfaceRDPDFPage_1ae627b70274636802f75f94d7f822e724)`()` | check if page rendering is finished.
`public virtual float `[`reflowPrepare:width:`](RDPDFPage.md#interfaceRDPDFPage_1ab4b7c79d4a8aa69289774e38231c2c22)`(float,float scale)` | Start Reflow.
`public virtual bool `[`reflow:dib:orgx:`](RDPDFPage.md#interfaceRDPDFPage_1a90661cc2305e1b110c59624081fcffb4)`(`[`RDPDFDIB`](RDPDFDIB.md)` *,float,float orgy)` | Reflow to Bitmap object.
`public virtual int `[`getRotate`](RDPDFPage.md#interfaceRDPDFPage_1a9d948828abfc4eecf41404606f404b42)`()` | get rotate degree for page, example: 0 or 90
`public virtual bool `[`flatAnnots`](RDPDFPage.md#interfaceRDPDFPage_1a4e27faf526e594a7d5d818aa77307067)`()` | remove all annotations and display it as normal content on page.
`public virtual int `[`sign:appearence:box:cert_file:pswd:name:reason:location:`](RDPDFPage.md#interfaceRDPDFPage_1abe4a1fb6a288762171d0cba2daae51b1)`(`[`RDPDFDocForm`](RDPDFDocForm.md)` *,const `[`PDF_RECT`](PDF_RECT.md)` *,NSString *,NSString *,NSString *,NSString *,NSString *,NSString * contact)` | Sign and save the PDF file.
`public virtual void `[`objsStart:`](RDPDFPage.md#interfaceRDPDFPage_1a6bfb24aeda9f425198807c75e28d5306)`(bool rtol)` | get text objects to memory.
`public virtual int `[`objsCount`](RDPDFPage.md#interfaceRDPDFPage_1a422bb3db7e4e35dc1bdf933890f568b7)`()` | get chars count in this page.
`public virtual NSString * `[`objsString:from:`](RDPDFPage.md#interfaceRDPDFPage_1a7cd17fbc15ea45c8ad98b785aa0557bb)`(int,int to)` | get string from range.
`public virtual int `[`objsAlignWord:index:`](RDPDFPage.md#interfaceRDPDFPage_1a4db9671562265f98231b91e2b2eaa969)`(int,int dir)` | get index aligned by word.
`public virtual void `[`objsCharRect:index:`](RDPDFPage.md#interfaceRDPDFPage_1a27d208bc6dad10ace0e5836932bbe690)`(int,`[`PDF_RECT`](PDF_RECT.md)` * rect)` | get char's box in PDF coordinate system, this can be invoked after ObjsStart
`public virtual int `[`objsGetCharIndex:x:`](RDPDFPage.md#interfaceRDPDFPage_1adb3fa5cca76e775c3b81b9640a7f6243)`(float,float y)` | get char index nearest to point
`public virtual `[`RDPDFFinder`](RDPDFFinder.md)` * `[`find:key:match_case:`](RDPDFPage.md#interfaceRDPDFPage_1a5337ad1070e23a54837af89bdcb425d3)`(NSString *,bool,bool whole_word)` | create a find session.
`public virtual `[`RDPDFFinder`](RDPDFFinder.md)` * `[`find2:key:match_case:whole_word:`](RDPDFPage.md#interfaceRDPDFPage_1a521143ab50f6a1558f08ea70dc6d1b36)`(NSString *,bool,bool,bool skip_blanks)` | create a find session.
`public virtual int `[`annotCount`](RDPDFPage.md#interfaceRDPDFPage_1a80f2f50c0b79b002c7506c2e62317f29)`()` | get annotations count in this page.
`public virtual `[`RDPDFAnnot`](RDPDFAnnot.md)` * `[`annotAtIndex:`](RDPDFPage.md#interfaceRDPDFPage_1a55b0ae14816bb092c8de9139d84c0e23)`(int index)` | get annotations by index.
`public virtual `[`RDPDFAnnot`](RDPDFAnnot.md)` * `[`annotAtPoint:x:`](RDPDFPage.md#interfaceRDPDFPage_1a63a59a55d07ce9bc7b11d06d6a080fac)`(float,float y)` | get annotations by PDF point.
`public virtual `[`RDPDFAnnot`](RDPDFAnnot.md)` * `[`annotByName:`](RDPDFPage.md#interfaceRDPDFPage_1abf2a64c72ca008f5115ea1566836db3b)`(NSString * name)` | get annotation by name.
`public virtual bool `[`copyAnnot:annot:`](RDPDFPage.md#interfaceRDPDFPage_1a2331ea92d6a00af6073a602e0beb227a)`(`[`RDPDFAnnot`](RDPDFAnnot.md)` *,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` | clone an annotation object to this page.
`public virtual bool `[`addAnnot:ref:`](RDPDFPage.md#interfaceRDPDFPage_1af3a56708dc1eb3983894b9fede88fa57)`(`[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)`,int index)` | 
`public virtual bool `[`addAnnotPopup:parent:rect:`](RDPDFPage.md#interfaceRDPDFPage_1ada30bb563d2fda98b0b7a9a4f735dcf3)`(`[`RDPDFAnnot`](RDPDFAnnot.md)` *,const `[`PDF_RECT`](PDF_RECT.md)` *,bool open)` | 
`public virtual bool `[`addAnnotMarkup:index1:index2:type:`](RDPDFPage.md#interfaceRDPDFPage_1a58d623b7eb40920d071281cabb263b11)`(int,int,int,int color)` | add a text-markup annotation to page.
`public virtual bool `[`addAnnotInk:`](RDPDFPage.md#interfaceRDPDFPage_1a6b17611f35b91362481635943abca465)`(`[`RDPDFInk`](RDPDFInk.md)` * ink)` | add hand-writing to page.
`public virtual bool `[`addAnnotGoto:rect:dest:`](RDPDFPage.md#interfaceRDPDFPage_1a440631ab2ffae00bbc5830a543f49f1d)`(const `[`PDF_RECT`](PDF_RECT.md)` *,int,float top)` | add goto-page link to page.
`public virtual bool `[`addAnnotURI:uri:`](RDPDFPage.md#interfaceRDPDFPage_1a88db18f9f9723bc4411a7e0e9463344f)`(NSString *,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` | add URL link to page.
`public virtual bool `[`addAnnotLine:pt1:pt2:style1:style2:width:color:`](RDPDFPage.md#interfaceRDPDFPage_1a0a6d4b77b518a09bc7254256ea1afa74)`(const `[`PDF_POINT`](PDF_POINT.md)` *,const `[`PDF_POINT`](PDF_POINT.md)` *,int,int,float,int,int icolor)` | add line to page.
`public virtual bool `[`addAnnotRect:rect:width:color:`](RDPDFPage.md#interfaceRDPDFPage_1a1f7cea3d94bcb1fba3e8915df65f5d1c)`(const `[`PDF_RECT`](PDF_RECT.md)` *,float,int,int icolor)` | add rectangle to page.
`public virtual bool `[`addAnnotEllipse:rect:width:color:`](RDPDFPage.md#interfaceRDPDFPage_1a188220f4f93523256bcab3cf5ed76cfa)`(const `[`PDF_RECT`](PDF_RECT.md)` *,float,int,int icolor)` | add ellipse to page.
`public virtual bool `[`addAnnotPolygon:path:color:fill_color:`](RDPDFPage.md#interfaceRDPDFPage_1a74c661a69b2ac2d5e05a6b45290cf239)`(`[`RDPDFPath`](RDPDFPath.md)` *,int,int,float width)` | add polygon to page.
`public virtual bool `[`addAnnotPolyline:c:style1:style2:color:fill_color:`](RDPDFPage.md#interfaceRDPDFPage_1a7157f61c3482fb0f3d1c7bae3efe5674)`(`[`RDPDFPath`](RDPDFPath.md)` *,int,int,int,int,float width)` | add polyline to page.
`public virtual bool `[`addAnnotNote:`](RDPDFPage.md#interfaceRDPDFPage_1a90490ee610321f780d446983bcccd677)`(const `[`PDF_POINT`](PDF_POINT.md)` * pt)` | add a sticky text annotation to page.
`public virtual bool `[`addAnnotStamp:icon:`](RDPDFPage.md#interfaceRDPDFPage_1a9738d9d83204fd6c788d13530e53603a)`(int,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` | add an Rubber Stamp to page.
`public virtual bool `[`addAnnotBitmap0:mat:dimage:`](RDPDFPage.md#interfaceRDPDFPage_1ac5b49ccd964e21df74133cc1666c08ab)`(`[`RDPDFMatrix`](RDPDFMatrix.md)` *,`[`RDPDFDocImage`](RDPDFDocImage.md)` *,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` | add bitmap annotation to page to invoke this function, developers should call RDPDFPage.objsStart or RDPDFPage.render before.
`public virtual bool `[`addAnnotBitmap:dimage:`](RDPDFPage.md#interfaceRDPDFPage_1a39439b231b5264d8ec62088be071e344)`(`[`RDPDFDocImage`](RDPDFDocImage.md)` *,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` | 
`public virtual bool `[`addAnnotRichMedia:path_player:path_content:type:dimage:`](RDPDFPage.md#interfaceRDPDFPage_1a6880779501b1097a94b7a2ad3bce1d5c)`(NSString *,NSString *,int,`[`RDPDFDocImage`](RDPDFDocImage.md)` *,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` | add a RichMedia annotation to page.
`public virtual bool `[`addAnnotAttachment:att:icon:`](RDPDFPage.md#interfaceRDPDFPage_1a0a5ba3a92e887eac5031efd5bd035930)`(NSString *,int,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` | add a file as an attachment to page.
`public virtual `[`PDF_PAGE_FONT`](#PDFIOS_8h_1a6b7a0c68465fa16be729a34c59036832)` `[`addResFont:`](RDPDFPage.md#interfaceRDPDFPage_1a70fe87b5e2d300adc60890c5a193d62b)`(`[`RDPDFDocFont`](RDPDFDocFont.md)` * font)` | add a font as resource of this page.
`public virtual `[`PDF_PAGE_IMAGE`](#PDFIOS_8h_1a9968933247f14d1118f3918c60fc5f39)` `[`addResImage:`](RDPDFPage.md#interfaceRDPDFPage_1a5be25fc435291068340b7757fe30be29)`(`[`RDPDFDocImage`](RDPDFDocImage.md)` * image)` | add an image as resource of this page.
`public virtual `[`PDF_PAGE_GSTATE`](#PDFIOS_8h_1ac134312291cce8f04c3f1557fe69017b)` `[`addResGState:`](RDPDFPage.md#interfaceRDPDFPage_1ab759f627b1291233b24183ee226a3547)`(`[`RDPDFDocGState`](RDPDFDocGState.md)` * gstate)` | add GraphicState as resource of this page.
`public virtual `[`PDF_PAGE_FORM`](#PDFIOS_8h_1afa77239988edb4636c10c0e3b7043a6e)` `[`addResForm:`](RDPDFPage.md#interfaceRDPDFPage_1ab8535ff10f0dd93c342dfff7c0278e92)`(`[`RDPDFDocForm`](RDPDFDocForm.md)` * form)` | add Form as resource of this page.
`public virtual bool `[`addContent:content:`](RDPDFPage.md#interfaceRDPDFPage_1aef019e62c22e51554fbe14397c5d4696)`(`[`RDPDFPageContent`](RDPDFPageContent.md)` *,bool flush)` | add content stream to this page.
`public virtual bool `[`addAnnotEditText:`](RDPDFPage.md#interfaceRDPDFPage_1ab013d05c2ad2ea025ef36664fa6482c4)`(const `[`PDF_RECT`](PDF_RECT.md)` * rect)` | add an edit-box.
`protected `[`PDF_PAGE`](#PDFIOS_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`m_page`](RDPDFPage.md#interfaceRDPDFPage_1a20ffda236f3b9191bf6ae45b9726147b) | 

## Members

#### `{property} `[`PDF_PAGE`](#PDFIOS_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`handle`](RDPDFPage.md#interfaceRDPDFPage_1a9ec9af15524c4cf909a50acad26825fa) {#interfaceRDPDFPage_1a9ec9af15524c4cf909a50acad26825fa}

#### `public virtual id `[`init:`](RDPDFPage.md#interfaceRDPDFPage_1abe2acc1417b69d57a0814d4841f426ae)`(`[`PDF_PAGE`](#PDFIOS_8h_1ae2c24a0461fe31c64fff6033b43b3222)` hand)` {#interfaceRDPDFPage_1abe2acc1417b69d57a0814d4841f426ae}

create [RDPDFPage](RDPDFPage.md) object, this method is not supplied for developers, but invoked inner.

#### `public virtual `[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceGetRef`](RDPDFPage.md#interfaceRDPDFPage_1ad2bb5c69dd6c92520186f4baeadbf5ed)`()` {#interfaceRDPDFPage_1ad2bb5c69dd6c92520186f4baeadbf5ed}

advanced function to get reference of annotation object.

this method require premium license. 
#### Returns
reference

#### `public virtual void `[`advanceReload`](RDPDFPage.md#interfaceRDPDFPage_1abfbe4f816f341f1289e5e581c23a0a32)`()` {#interfaceRDPDFPage_1abfbe4f816f341f1289e5e581c23a0a32}

advanced function to reload annotation object, after advanced methods update annotation object data.

this method require premium license.

#### `public virtual bool `[`importAnnot:rect:dat:`](RDPDFPage.md#interfaceRDPDFPage_1a232c257806928f0a840babe7c5449b0c)`(const `[`PDF_RECT`](PDF_RECT.md)` *,const unsigned char *,int dat_len)` {#interfaceRDPDFPage_1a232c257806928f0a840babe7c5449b0c}

annotation from memory(byte array) a premium license is required for this method.

#### Parameters
* `rect` [left, top, right, bottom] in PDF coordinate. which is the import annotation's position. 

* `data` data returned from RDPDFPage.export() 

* `data_len` data length 

#### Returns
true or false.

#### `public virtual bool `[`renderThumb:`](RDPDFPage.md#interfaceRDPDFPage_1a41ad56e81c854dae7411c886668820d5)`(`[`RDPDFDIB`](RDPDFDIB.md)` * dib)` {#interfaceRDPDFPage_1a41ad56e81c854dae7411c886668820d5}

render thumb image to dib object.

the image always scale and displayed in center of dib. 
#### Parameters
* `dib` DIB to render 

#### Returns
true if the page has thumb image, or false.

#### `public virtual void `[`renderPrepare:`](RDPDFPage.md#interfaceRDPDFPage_1a722d47843bd4a8d1253df320690bb85f)`(`[`RDPDFDIB`](RDPDFDIB.md)` * dib)` {#interfaceRDPDFPage_1a722d47843bd4a8d1253df320690bb85f}

prepare to render, this method just erase DIB to white.

#### `public virtual bool `[`render:dib:mat:`](RDPDFPage.md#interfaceRDPDFPage_1a7f07904968c724c31797565a45c20b52)`(`[`RDPDFDIB`](RDPDFDIB.md)` *,`[`RDPDFMatrix`](RDPDFMatrix.md)` *,int quality)` {#interfaceRDPDFPage_1a7f07904968c724c31797565a45c20b52}

render page to dib object.

this function returned for cancelled or finished. before render, you need invoke RenderPrePare. 
#### Parameters
* `dib` DIB object to render. obtained by Global.dibGet(). 

* `mat` Matrix object define scale, rotate, translate operations. 

* `quality` render quality applied to Image rendering. 0: draft 1: normal 2: best quality. 

#### Returns
true or false.

#### `public virtual void `[`renderCancel`](RDPDFPage.md#interfaceRDPDFPage_1adbe96f2929d904398355d7aa71eb2445)`()` {#interfaceRDPDFPage_1adbe96f2929d904398355d7aa71eb2445}

set page status to cancelled and cancel render function.

#### `public virtual bool `[`renderIsFinished`](RDPDFPage.md#interfaceRDPDFPage_1ae627b70274636802f75f94d7f822e724)`()` {#interfaceRDPDFPage_1ae627b70274636802f75f94d7f822e724}

check if page rendering is finished.

#### Returns
true or false

#### `public virtual float `[`reflowPrepare:width:`](RDPDFPage.md#interfaceRDPDFPage_1ab4b7c79d4a8aa69289774e38231c2c22)`(float,float scale)` {#interfaceRDPDFPage_1ab4b7c79d4a8aa69289774e38231c2c22}

Start Reflow.

this method require professional or premium license 
#### Parameters
* `width` input width, function calculate height. 

* `scale` scale base to 72 DPI, 2.0 means 144 DPI. the reflowed text will displayed in scale 

#### Returns
the height that reflow needed.

#### `public virtual bool `[`reflow:dib:orgx:`](RDPDFPage.md#interfaceRDPDFPage_1a90661cc2305e1b110c59624081fcffb4)`(`[`RDPDFDIB`](RDPDFDIB.md)` *,float,float orgy)` {#interfaceRDPDFPage_1a90661cc2305e1b110c59624081fcffb4}

Reflow to Bitmap object.

this method require professional or premium license 
#### Parameters
* `dib` dib object to reflow 

* `orgx` origin x coordinate 

* `orgy` origin y coordinate 

#### Returns
true or false

#### `public virtual int `[`getRotate`](RDPDFPage.md#interfaceRDPDFPage_1a9d948828abfc4eecf41404606f404b42)`()` {#interfaceRDPDFPage_1a9d948828abfc4eecf41404606f404b42}

get rotate degree for page, example: 0 or 90

#### Returns
rotate degree for page

#### `public virtual bool `[`flatAnnots`](RDPDFPage.md#interfaceRDPDFPage_1a4e27faf526e594a7d5d818aa77307067)`()` {#interfaceRDPDFPage_1a4e27faf526e594a7d5d818aa77307067}

remove all annotations and display it as normal content on page.

this method require premium license. 
#### Returns
true or false

#### `public virtual int `[`sign:appearence:box:cert_file:pswd:name:reason:location:`](RDPDFPage.md#interfaceRDPDFPage_1abe4a1fb6a288762171d0cba2daae51b1)`(`[`RDPDFDocForm`](RDPDFDocForm.md)` *,const `[`PDF_RECT`](PDF_RECT.md)` *,NSString *,NSString *,NSString *,NSString *,NSString *,NSString * contact)` {#interfaceRDPDFPage_1abe4a1fb6a288762171d0cba2daae51b1}

Sign and save the PDF file.

this method required premium license, and signed feature native libs, which has bigger size. 
#### Parameters
* `appearence` appearance icon for signature DocForm object return from newForm 

* `box` RECT for sign field 

* `cert_file` a cert file like .p12 or .pfx file, DER encoded cert file. 

* `pswd` password to open cert file. 

* `name` signer name string. 

* `reason` sign reason will write to signature. 

* `location` signature location will write to signature. 

* `contact` contact info will write to signature. 

#### Returns
0 mean OK -1: generate parameters error. -2: it is not signature field, or field has already signed. -3: invalid annotation data. -4: save PDF file failed. -5: cert file open failed.

#### `public virtual void `[`objsStart:`](RDPDFPage.md#interfaceRDPDFPage_1a6bfb24aeda9f425198807c75e28d5306)`(bool rtol)` {#interfaceRDPDFPage_1a6bfb24aeda9f425198807c75e28d5306}

get text objects to memory.

a standard license is required for this method

#### `public virtual int `[`objsCount`](RDPDFPage.md#interfaceRDPDFPage_1a422bb3db7e4e35dc1bdf933890f568b7)`()` {#interfaceRDPDFPage_1a422bb3db7e4e35dc1bdf933890f568b7}

get chars count in this page.

this can be invoked after ObjsStart a standard license is required for this method 
#### Returns
count or 0 if ObjsStart not invoked.

#### `public virtual NSString * `[`objsString:from:`](RDPDFPage.md#interfaceRDPDFPage_1a7cd17fbc15ea45c8ad98b785aa0557bb)`(int,int to)` {#interfaceRDPDFPage_1a7cd17fbc15ea45c8ad98b785aa0557bb}

get string from range.

this can be invoked after ObjsStart 
#### Parameters
* `from` 0 based unicode index. 

* `to` 0 based unicode index. 

#### Returns
string or null.

#### `public virtual int `[`objsAlignWord:index:`](RDPDFPage.md#interfaceRDPDFPage_1a4db9671562265f98231b91e2b2eaa969)`(int,int dir)` {#interfaceRDPDFPage_1a4db9671562265f98231b91e2b2eaa969}

get index aligned by word.

this can be invoked after ObjsStart 
#### Parameters
* `index` 0 based unicode index. 

* `dir` if dir < 0, get start index of the word. otherwise get last index of the word. 

#### Returns
new index value.

#### `public virtual void `[`objsCharRect:index:`](RDPDFPage.md#interfaceRDPDFPage_1a27d208bc6dad10ace0e5836932bbe690)`(int,`[`PDF_RECT`](PDF_RECT.md)` * rect)` {#interfaceRDPDFPage_1a27d208bc6dad10ace0e5836932bbe690}

get char's box in PDF coordinate system, this can be invoked after ObjsStart

#### Parameters
* `index` 0 based unicode index. 

* `rect` return 4 elements for PDF rectangle.

#### `public virtual int `[`objsGetCharIndex:x:`](RDPDFPage.md#interfaceRDPDFPage_1adb3fa5cca76e775c3b81b9640a7f6243)`(float,float y)` {#interfaceRDPDFPage_1adb3fa5cca76e775c3b81b9640a7f6243}

get char index nearest to point

#### Parameters
* `x` point as [x,y] in PDF coordinate. 

* `y` point as [x,y] in PDF coordinate. 

#### Returns
char index or -1 failed.

#### `public virtual `[`RDPDFFinder`](RDPDFFinder.md)` * `[`find:key:match_case:`](RDPDFPage.md#interfaceRDPDFPage_1a5337ad1070e23a54837af89bdcb425d3)`(NSString *,bool,bool whole_word)` {#interfaceRDPDFPage_1a5337ad1070e23a54837af89bdcb425d3}

create a find session.

this can be invoked after ObjsStart 
#### Parameters
* `key` key string to find. 

* `match_case` match case? 

* `whole_word` match whole word? 

#### Returns
handle of find session, or 0 if no found.

#### `public virtual `[`RDPDFFinder`](RDPDFFinder.md)` * `[`find2:key:match_case:whole_word:`](RDPDFPage.md#interfaceRDPDFPage_1a521143ab50f6a1558f08ea70dc6d1b36)`(NSString *,bool,bool,bool skip_blanks)` {#interfaceRDPDFPage_1a521143ab50f6a1558f08ea70dc6d1b36}

create a find session.

this can be invoked after ObjsStart this function treats line break as blank char. 
#### Parameters
* `key` key string to find. 

* `match_case` match case? 

* `whole_word` match whole word? 

* `skip_blank` skip blank? 

#### Returns
handle of find session, or 0 if no found.

#### `public virtual int `[`annotCount`](RDPDFPage.md#interfaceRDPDFPage_1a80f2f50c0b79b002c7506c2e62317f29)`()` {#interfaceRDPDFPage_1a80f2f50c0b79b002c7506c2e62317f29}

get annotations count in this page.

this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Returns
count

#### `public virtual `[`RDPDFAnnot`](RDPDFAnnot.md)` * `[`annotAtIndex:`](RDPDFPage.md#interfaceRDPDFPage_1a55b0ae14816bb092c8de9139d84c0e23)`(int index)` {#interfaceRDPDFPage_1a55b0ae14816bb092c8de9139d84c0e23}

get annotations by index.

this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `index` 0 based index value. range:[0, GetAnnotCount()-1] 

#### Returns
handle of annotation, valid until Close invoked.

#### `public virtual `[`RDPDFAnnot`](RDPDFAnnot.md)` * `[`annotAtPoint:x:`](RDPDFPage.md#interfaceRDPDFPage_1a63a59a55d07ce9bc7b11d06d6a080fac)`(float,float y)` {#interfaceRDPDFPage_1a63a59a55d07ce9bc7b11d06d6a080fac}

get annotations by PDF point.

this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `x` x value in PDF coordinate system. 

* `y` y value in PDF coordinate system. 

#### Returns
handle of annotation, valid until Close invoked.

#### `public virtual `[`RDPDFAnnot`](RDPDFAnnot.md)` * `[`annotByName:`](RDPDFPage.md#interfaceRDPDFPage_1abf2a64c72ca008f5115ea1566836db3b)`(NSString * name)` {#interfaceRDPDFPage_1abf2a64c72ca008f5115ea1566836db3b}

get annotation by name.

this can be invoked after ObjsStart or Render or RenderToBmp. this method require professional or premium license 
#### Parameters
* `name` name string in "NM" entry of annotation. 

#### Returns
Annotation object, valid until Page.Close invoked.

#### `public virtual bool `[`copyAnnot:annot:`](RDPDFPage.md#interfaceRDPDFPage_1a2331ea92d6a00af6073a602e0beb227a)`(`[`RDPDFAnnot`](RDPDFAnnot.md)` *,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` {#interfaceRDPDFPage_1a2331ea92d6a00af6073a602e0beb227a}

clone an annotation object to this page.

this method need a professional or premium license. 
#### Parameters
* `annot` annotation object returned from RDPDFPage.annotAtIndex or RDPDFPage.annotAtPoint Annotation object must be in this document. 

* `rect` [left, top, right, bottom] in PDF coordinate. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnot:ref:`](RDPDFPage.md#interfaceRDPDFPage_1af3a56708dc1eb3983894b9fede88fa57)`(`[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)`,int index)` {#interfaceRDPDFPage_1af3a56708dc1eb3983894b9fede88fa57}

#### `public virtual bool `[`addAnnotPopup:parent:rect:`](RDPDFPage.md#interfaceRDPDFPage_1ada30bb563d2fda98b0b7a9a4f735dcf3)`(`[`RDPDFAnnot`](RDPDFAnnot.md)` *,const `[`PDF_RECT`](PDF_RECT.md)` *,bool open)` {#interfaceRDPDFPage_1ada30bb563d2fda98b0b7a9a4f735dcf3}

#### `public virtual bool `[`addAnnotMarkup:index1:index2:type:`](RDPDFPage.md#interfaceRDPDFPage_1a58d623b7eb40920d071281cabb263b11)`(int,int,int,int color)` {#interfaceRDPDFPage_1a58d623b7eb40920d071281cabb263b11}

add a text-markup annotation to page.

you should re-render page to display modified data. this can be only invoked after ObjsStart. this method valid in professional or premium version 
#### Parameters
* `index1` first char index 

* `index2` second char index 

* `type` type as following: 0: Highlight 1: Underline 2: StrikeOut 3: Highlight without round corner 4: Squiggly underline. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotInk:`](RDPDFPage.md#interfaceRDPDFPage_1a6b17611f35b91362481635943abca465)`(`[`RDPDFInk`](RDPDFInk.md)` * ink)` {#interfaceRDPDFPage_1a6b17611f35b91362481635943abca465}

add hand-writing to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `ink` Ink object in PDF coordinate. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotGoto:rect:dest:`](RDPDFPage.md#interfaceRDPDFPage_1a440631ab2ffae00bbc5830a543f49f1d)`(const `[`PDF_RECT`](PDF_RECT.md)` *,int,float top)` {#interfaceRDPDFPage_1a440631ab2ffae00bbc5830a543f49f1d}

add goto-page link to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `rect` link area rect [left, top, right, bottom] in PDF coordinate. 

* `dest` 0 based pageno to jump. 

* `top` y coordinate in PDF coordinate, page.height is top of page. and 0 is bottom of page. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotURI:uri:`](RDPDFPage.md#interfaceRDPDFPage_1a88db18f9f9723bc4411a7e0e9463344f)`(NSString *,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` {#interfaceRDPDFPage_1a88db18f9f9723bc4411a7e0e9463344f}

add URL link to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `rect` link area rect [left, top, right, bottom] in PDF coordinate. 

* `uri` url address, example: "http://www.radaee.com/en" 

#### Returns
true or false

#### `public virtual bool `[`addAnnotLine:pt1:pt2:style1:style2:width:color:`](RDPDFPage.md#interfaceRDPDFPage_1a0a6d4b77b518a09bc7254256ea1afa74)`(const `[`PDF_POINT`](PDF_POINT.md)` *,const `[`PDF_POINT`](PDF_POINT.md)` *,int,int,float,int,int icolor)` {#interfaceRDPDFPage_1a0a6d4b77b518a09bc7254256ea1afa74}

add line to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `pt1` start point in PDF coordinate, 2 elements for x,y 

* `pt2` end point in PDF coordinate, 2 elements for x,y 

* `style1` style for start point: 0: None 1: Arrow 2: Closed Arrow 3: Square 4: Circle 5: Butt 6: Diamond 7: Reverted Arrow 8: Reverted Closed Arrow 9: Slash 

* `style2` style for end point, values are same as style1. 

* `width` line width in DIB coordinate 

* `color` line color. same as addAnnotRect. 

* `icolor` fill color, used to fill arrows of the line. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotRect:rect:width:color:`](RDPDFPage.md#interfaceRDPDFPage_1a1f7cea3d94bcb1fba3e8915df65f5d1c)`(const `[`PDF_RECT`](PDF_RECT.md)` *,float,int,int icolor)` {#interfaceRDPDFPage_1a1f7cea3d94bcb1fba3e8915df65f5d1c}

add rectangle to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `rect` 4 elements for left, top, right, bottom in PDF coordinate system 

* `width` line width in PDF coordinate. 

* `color` rectangle color, formated as 0xAARRGGBB 

* `icolor` fill color in rectangle, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 

#### Returns
true or false

#### `public virtual bool `[`addAnnotEllipse:rect:width:color:`](RDPDFPage.md#interfaceRDPDFPage_1a188220f4f93523256bcab3cf5ed76cfa)`(const `[`PDF_RECT`](PDF_RECT.md)` *,float,int,int icolor)` {#interfaceRDPDFPage_1a188220f4f93523256bcab3cf5ed76cfa}

add ellipse to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `rect` 4 elements for left, top, right, bottom in PDF coordinate system 

* `width` line width in PDF coordinate 

* `color` ellipse color, formated as 0xAARRGGBB 

* `icolor` fill color in ellipse, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 

#### Returns
true or false

#### `public virtual bool `[`addAnnotPolygon:path:color:fill_color:`](RDPDFPage.md#interfaceRDPDFPage_1a74c661a69b2ac2d5e05a6b45290cf239)`(`[`RDPDFPath`](RDPDFPath.md)` *,int,int,float width)` {#interfaceRDPDFPage_1a74c661a69b2ac2d5e05a6b45290cf239}

add polygon to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method require professional or premium license 
#### Parameters
* `path` must be a set of unclosed lines. do not container any move-to operation except the first point in the path. 

* `color` stroke color formated as 0xAARRGGBB. 

* `fill_color` fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 

* `width` stroke width in PDF coordinate 

#### Returns
true or false. the added annotation can be obtained by RDPDFPage.annotAtIndex([annotCount](RDPDFPage.md#interfaceRDPDFPage_1a80f2f50c0b79b002c7506c2e62317f29)- 1), if this method return true.

#### `public virtual bool `[`addAnnotPolyline:c:style1:style2:color:fill_color:`](RDPDFPage.md#interfaceRDPDFPage_1a7157f61c3482fb0f3d1c7bae3efe5674)`(`[`RDPDFPath`](RDPDFPath.md)` *,int,int,int,int,float width)` {#interfaceRDPDFPage_1a7157f61c3482fb0f3d1c7bae3efe5674}

add polyline to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method require professional or premium license 
#### Parameters
* `path` must be a set of unclosed lines. do not container any move-to operation except the first point in the path. 

* `style1` style for start point: 0: None 1: Arrow 2: Closed Arrow 3: Square 4: Circle 5: Butt 6: Diamond 7: Reverted Arrow 8: Reverted Closed Arrow 9: Slash 

* `style2` style for end point, values are same as style1. 

* `color` stroke color formated as 0xAARRGGBB. 

* `fill_color` fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 

* `width` stroke width in PDF coordinate 

#### Returns
true or false. the added annotation can be obtained by RDPDFPage.annotAtIndex([annotCount](RDPDFPage.md#interfaceRDPDFPage_1a80f2f50c0b79b002c7506c2e62317f29)- 1), if this method return true.

#### `public virtual bool `[`addAnnotNote:`](RDPDFPage.md#interfaceRDPDFPage_1a90490ee610321f780d446983bcccd677)`(const `[`PDF_POINT`](PDF_POINT.md)` * pt)` {#interfaceRDPDFPage_1a90490ee610321f780d446983bcccd677}

add a sticky text annotation to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `pt` 2 elements: x, y in PDF coordinate system. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotStamp:icon:`](RDPDFPage.md#interfaceRDPDFPage_1a9738d9d83204fd6c788d13530e53603a)`(int,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` {#interfaceRDPDFPage_1a9738d9d83204fd6c788d13530e53603a}

add an Rubber Stamp to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `rect` icon area rect [left, top, right, bottom] in PDF coordinate. 

* `icon` predefined value as below: 0: "Draft"(default icon) 1: "Approved" 2: "Experimental" 3: "NotApproved" 4: "AsIs" 5: "Expired" 6: "NotForPublicRelease" 7: "Confidential" 8: "Final" 9: "Sold" 10: "Departmental" 11: "ForComment" 12: "TopSecret" 13: "ForPublicRelease" 14: "Accepted" 15: "Rejected" 16: "Witness" 17: "InitialHere" 18: "SignHere" 19: "Void" 20: "Completed" 21: "PreliminaryResults" 22: "InformationOnly" 23: "End" 

#### Returns
true or false. the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true.

#### `public virtual bool `[`addAnnotBitmap0:mat:dimage:`](RDPDFPage.md#interfaceRDPDFPage_1ac5b49ccd964e21df74133cc1666c08ab)`(`[`RDPDFMatrix`](RDPDFMatrix.md)` *,`[`RDPDFDocImage`](RDPDFDocImage.md)` *,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` {#interfaceRDPDFPage_1ac5b49ccd964e21df74133cc1666c08ab}

add bitmap annotation to page to invoke this function, developers should call RDPDFPage.objsStart or RDPDFPage.render before.

this function valid in professional or premium license. you should re-render page to display modified data. 
#### Parameters
* `matrix` Matrix object passed to RDPDFPage.render 

* `dimg` bitmap data, must be in RGBA color space. 

* `rect` rect in PDF coordinate. 

#### Returns
true or false

#### `public virtual bool `[`addAnnotBitmap:dimage:`](RDPDFPage.md#interfaceRDPDFPage_1a39439b231b5264d8ec62088be071e344)`(`[`RDPDFDocImage`](RDPDFDocImage.md)` *,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` {#interfaceRDPDFPage_1a39439b231b5264d8ec62088be071e344}

#### `public virtual bool `[`addAnnotRichMedia:path_player:path_content:type:dimage:`](RDPDFPage.md#interfaceRDPDFPage_1a6880779501b1097a94b7a2ad3bce1d5c)`(NSString *,NSString *,int,`[`RDPDFDocImage`](RDPDFDocImage.md)` *,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` {#interfaceRDPDFPage_1a6880779501b1097a94b7a2ad3bce1d5c}

add a RichMedia annotation to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method require professional or premium license, and RDPDFDoc.setCache invoked. 
#### Parameters
* `path_player` path-name to flash player. example: "/sdcard/VideoPlayer.swf", "/sdcard/AudioPlayer.swf" 

* `path_content` path-name to RichMedia content. example: "/sdcard/video.mp4", "/sdcard/audio.mp3" 

* `type` 0: Video, 1: Audio, 2: Flash, 3: 3D Video like *.mpg, *.mp4 ... Audio like *.mp3 ... 

* `dimage` DocImage object return from RDPDFDoc.NewImage. 

* `rect` 4 elements: left, top, right, bottom in PDF coordinate system. 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotAttachment:att:icon:`](RDPDFPage.md#interfaceRDPDFPage_1a0a5ba3a92e887eac5031efd5bd035930)`(NSString *,int,const `[`PDF_RECT`](PDF_RECT.md)` * rect)` {#interfaceRDPDFPage_1a0a5ba3a92e887eac5031efd5bd035930}

add a file as an attachment to page.

you should re-render page to display modified data. this can be invoked after ObjsStart or Render or RenderToBmp. this method valid in professional or premium version 
#### Parameters
* `att` absolute path name to the file. 

* `icon` icon display to the page. values as: 0: PushPin 1: Graph 2: Paperclip 3: Tag 

* `rect` 4 elements: left, top, right, bottom in PDF coordinate system. 

#### Returns
true or false.

#### `public virtual `[`PDF_PAGE_FONT`](#PDFIOS_8h_1a6b7a0c68465fa16be729a34c59036832)` `[`addResFont:`](RDPDFPage.md#interfaceRDPDFPage_1a70fe87b5e2d300adc60890c5a193d62b)`(`[`RDPDFDocFont`](RDPDFDocFont.md)` * font)` {#interfaceRDPDFPage_1a70fe87b5e2d300adc60890c5a193d62b}

add a font as resource of this page.

a premium license is required for this method. 
#### Parameters
* `font` font object created by RDPDFDoc.newFontCID 

#### Returns
ResFont or null.

#### `public virtual `[`PDF_PAGE_IMAGE`](#PDFIOS_8h_1a9968933247f14d1118f3918c60fc5f39)` `[`addResImage:`](RDPDFPage.md#interfaceRDPDFPage_1a5be25fc435291068340b7757fe30be29)`(`[`RDPDFDocImage`](RDPDFDocImage.md)` * image)` {#interfaceRDPDFPage_1a5be25fc435291068340b7757fe30be29}

add an image as resource of this page.

a premium license is required for this method. 
#### Parameters
* `image` image object created by RDPDFDoc.newImageXXX 

#### Returns
null means failed.

#### `public virtual `[`PDF_PAGE_GSTATE`](#PDFIOS_8h_1ac134312291cce8f04c3f1557fe69017b)` `[`addResGState:`](RDPDFPage.md#interfaceRDPDFPage_1ab759f627b1291233b24183ee226a3547)`(`[`RDPDFDocGState`](RDPDFDocGState.md)` * gstate)` {#interfaceRDPDFPage_1ab759f627b1291233b24183ee226a3547}

add GraphicState as resource of this page.

a premium license is required for this method. 
#### Parameters
* `gstate` ExtGraphicState created by [newGState (RDPDFDoc)](RDPDFDoc.md#interfaceRDPDFDoc_1ad7331d2257980bb8177ff63ef61b3e25); 

#### Returns
null means failed.

#### `public virtual `[`PDF_PAGE_FORM`](#PDFIOS_8h_1afa77239988edb4636c10c0e3b7043a6e)` `[`addResForm:`](RDPDFPage.md#interfaceRDPDFPage_1ab8535ff10f0dd93c342dfff7c0278e92)`(`[`RDPDFDocForm`](RDPDFDocForm.md)` * form)` {#interfaceRDPDFPage_1ab8535ff10f0dd93c342dfff7c0278e92}

add Form as resource of this page.

a premium license is required for this method. 
#### Parameters
* `form` Form created by RDPDFDoc.NewForm 

#### Returns
null means failed.

#### `public virtual bool `[`addContent:content:`](RDPDFPage.md#interfaceRDPDFPage_1aef019e62c22e51554fbe14397c5d4696)`(`[`RDPDFPageContent`](RDPDFPageContent.md)` *,bool flush)` {#interfaceRDPDFPage_1aef019e62c22e51554fbe14397c5d4696}

add content stream to this page.

a premium license is required for this method. 
#### Parameters
* `content` PageContent object called PageContent.create(). 

#### Returns
true or false.

#### `public virtual bool `[`addAnnotEditText:`](RDPDFPage.md#interfaceRDPDFPage_1ab013d05c2ad2ea025ef36664fa6482c4)`(const `[`PDF_RECT`](PDF_RECT.md)` * rect)` {#interfaceRDPDFPage_1ab013d05c2ad2ea025ef36664fa6482c4}

add an edit-box.

to invoke this function, developers should call RDPDFPage.objsStart or RPDFPage.render before. this function valid in premium license. 
#### Parameters
* `rect` rect in PDF coordinate. 

#### Returns
true or false

#### `protected `[`PDF_PAGE`](#PDFIOS_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`m_page`](RDPDFPage.md#interfaceRDPDFPage_1a20ffda236f3b9191bf6ae45b9726147b) {#interfaceRDPDFPage_1a20ffda236f3b9191bf6ae45b9726147b}

