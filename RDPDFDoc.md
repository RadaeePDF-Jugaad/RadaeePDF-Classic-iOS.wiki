# class `RDPDFDoc` {#interfaceRDPDFDoc}

```
class RDPDFDoc
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)` `[`handle`](RDPDFDoc.md#interfaceRDPDFDoc_1a88e6033c3973113d73781cd34faf191a) | 
`public virtual int `[`open:path:`](RDPDFDoc.md#interfaceRDPDFDoc_1ade2ea87020a263a55d985ae83cbaf905)`(NSString *,NSString * password)` | open document.
`public virtual int `[`openMem:data:data_size:`](RDPDFDoc.md#interfaceRDPDFDoc_1a05f7c93fe06757cfe349dde1bdcb7627)`(void *,int,NSString * password)` | open document in memory.
`public virtual int `[`openStream:stream:`](RDPDFDoc.md#interfaceRDPDFDoc_1adee25f438a802042bebd3aab162970d8)`(id< `[`PDFStream`](#protocolPDFStream-p)` >,NSString * password)` | open document from stream.
`public virtual int `[`openWithCert:path:cert_file:`](RDPDFDoc.md#interfaceRDPDFDoc_1ad8a6d418cea5e3971d075970f87a7317)`(NSString *,NSString *,NSString * password)` | open PDF and decrypt PDF using public-key.
`public virtual int `[`openMemWithCert:data:data_size:cert_file:`](RDPDFDoc.md#interfaceRDPDFDoc_1a1228890a0274701f96df373479d33e47)`(void *,int,NSString *,NSString * password)` | open document from memory and decrypt PDF using public-key.
`public virtual int `[`openStreamWithCert:stream:cert_file:`](RDPDFDoc.md#interfaceRDPDFDoc_1a9c575391b70822d1dd480985c5de8cbc)`(id< `[`PDFStream`](#protocolPDFStream-p)` >,NSString *,NSString * password)` | open document from stream and decrypt PDF using public-key.
`public virtual int `[`getLinearizedStatus`](RDPDFDoc.md#interfaceRDPDFDoc_1a00b0594191d0a027d924c5b13fb8ef02)`()` | get linearizied status.
`public virtual int `[`create:`](RDPDFDoc.md#interfaceRDPDFDoc_1a364fe4da284bbb1fe96a791bdec39b56)`(NSString * path)` | create a empty PDF document
`public virtual `[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceGetRef`](RDPDFDoc.md#interfaceRDPDFDoc_1af6d04e13c0e551031421d4979402867b)`()` | advanced function to get reference of catalog object(root object of PDF).
`public virtual void `[`advanceReload`](RDPDFDoc.md#interfaceRDPDFDoc_1a5591210b350fa8d29b7258a2bdd0624b)`()` | advanced function to reload document objects.
`public virtual `[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewFlateStream:source:`](RDPDFDoc.md#interfaceRDPDFDoc_1a0bb1293175d3eeb8a278bb61db3b20e7)`(const unsigned char *,int len)` | advanced function to create a stream using zflate compression(zlib).
`public virtual `[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewRawStream:source:`](RDPDFDoc.md#interfaceRDPDFDoc_1a7807f27a5a25ce9fd816c5d3ca32dce2)`(const unsigned char *,int len)` | advanced function to create a stream using raw data.
`public virtual `[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewIndirectObj`](RDPDFDoc.md#interfaceRDPDFDoc_1aa7ac492b4735651e6825c0d4a10e8f56)`()` | advanced function to create an empty indirect object to edit.
`public virtual `[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewIndirectObjAndCopy:`](RDPDFDoc.md#interfaceRDPDFDoc_1ae7fed90c494232b887c38cf742d4aba7)`(`[`RDPDFObj`](RDPDFObj.md)` * obj)` | advanced function to create an indirect object, and then copy source object to this indirect object.
`public virtual `[`RDPDFObj`](RDPDFObj.md)` * `[`advanceGetObj:`](RDPDFDoc.md#interfaceRDPDFDoc_1a4cededbafa0b37e028a51f5a84afc39a)`(`[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` ref)` | advanced function to get object from Document to edit.
`public virtual bool `[`setCache:`](RDPDFDoc.md#interfaceRDPDFDoc_1af2685a6bf37a5fda4fdf9433e288db10)`(NSString * path)` | set cache file to PDF.
`public virtual bool `[`setPageRotate:pageno:`](RDPDFDoc.md#interfaceRDPDFDoc_1a580567efffa04da6bede9e81c683bd85)`(int,int degree)` | set page rotate.
`public virtual bool `[`runJS:js:`](RDPDFDoc.md#interfaceRDPDFDoc_1ab2bb3a72afb64df853e2bdc9791c0650)`(NSString *,id< `[`PDFJSDelegate`](#protocolPDFJSDelegate-p)` > del)` | run javascript, NOTICE:considering some complex js, this method is not thread-safe.
`public virtual int `[`verifySign:`](RDPDFDoc.md#interfaceRDPDFDoc_1a483e3777f2c67ac560a78794dcad0482)`(`[`RDPDFSign`](RDPDFSign.md)` * sign)` | verify the signature a premium license is required for this method.
`public virtual bool `[`canSave`](RDPDFDoc.md#interfaceRDPDFDoc_1ab67977afb0f89e391463deeb6d3b2097)`()` | check if document can be modified or saved.
`public virtual bool `[`isEncrypted`](RDPDFDoc.md#interfaceRDPDFDoc_1a8f9949a1105d58a3deb97481dd0666be)`()` | is document encrypted?
`public virtual int `[`getEmbedFileCount`](RDPDFDoc.md#interfaceRDPDFDoc_1aa549f9690af4720bc447ac0299e3b2c4)`()` | get embed files count, for document level.
`public virtual NSString * `[`getEmbedFileName:`](RDPDFDoc.md#interfaceRDPDFDoc_1aca4855286c424840ccd156f724c636eb)`(int idx)` | get name of embed file.
`public virtual NSString * `[`getEmbedFileDesc:`](RDPDFDoc.md#interfaceRDPDFDoc_1a6f93d468c46f41befd23a5b19638b05f)`(int idx)` | get Description of embed file.
`public virtual bool `[`getEmbedFileData:idx:`](RDPDFDoc.md#interfaceRDPDFDoc_1abed0ad48680a285372c15d4cf03108a8)`(int,NSString * path)` | get embed file data, and save to save_path
`public virtual int `[`getJSCount`](RDPDFDoc.md#interfaceRDPDFDoc_1a9edc0e3c7c77c0cfdb95a345790706fd)`()` | get java script count, for document level.
`public virtual NSString * `[`getJSName:`](RDPDFDoc.md#interfaceRDPDFDoc_1ae8b9798fa25d58249e5a42d6c3f279f7)`(int idx)` | get name of javascript.
`public virtual NSString * `[`getJS:`](RDPDFDoc.md#interfaceRDPDFDoc_1a42a32a2e860962ead0dd4431b1c89033)`(int idx)` | get javascript.
`public virtual NSString * `[`exportForm`](RDPDFDoc.md#interfaceRDPDFDoc_1abeda910426dcf5042dbbb485756b34bd)`()` | export form data as xml string.
`public virtual NSString * `[`getXMP`](RDPDFDoc.md#interfaceRDPDFDoc_1abd9044c2a841d53dcbdf1626160417e5)`()` | get XMP string from document.
`public virtual bool `[`setXMP:`](RDPDFDoc.md#interfaceRDPDFDoc_1a59c4135c723014f10876015eac443060)`(NSString * xmp)` | set XMP string from document.
`public virtual bool `[`save`](RDPDFDoc.md#interfaceRDPDFDoc_1a369074d7544726e18fe6b434625a1fe4)`()` | save the document.
`public virtual bool `[`saveAs:dst:`](RDPDFDoc.md#interfaceRDPDFDoc_1a74973cc1ef385f2114c06432c0c91b4b)`(NSString *,bool rem_sec)` | save as the document to another file.
`public virtual bool `[`encryptAs:dst:upswd:opswd:perm:method:`](RDPDFDoc.md#interfaceRDPDFDoc_1a3266c3717ef4ea1bb347459e80e0b03f)`(NSString *,NSString *,NSString *,int,int,unsigned char * fid)` | encrypt PDF file as another file.
`public virtual NSString * `[`meta:`](RDPDFDoc.md#interfaceRDPDFDoc_1a3c5ad1efc810bcfedfe306b2df15f5aa)`(NSString * tag)` | get meta data for document.
`public virtual bool `[`setMeta:tag:`](RDPDFDoc.md#interfaceRDPDFDoc_1a7bd59c43063f32504ca1b57f0b43a132)`(NSString *,NSString * val)` | set meta data for document.
`public virtual bool `[`PDFID:`](RDPDFDoc.md#interfaceRDPDFDoc_1aa6d822e8920f61215f3fd54f8bdc271d)`(unsigned char * buf)` | get ID of PDF file.
`public virtual int `[`pageCount`](RDPDFDoc.md#interfaceRDPDFDoc_1aef5e6695157771d5664ad4e3e0b6eee9)`()` | get pages count.
`public virtual `[`PDF_SIZE`](PDF_SIZE.md)` `[`getPagesMaxSize`](RDPDFDoc.md#interfaceRDPDFDoc_1a1ca8c7c0a5137a053589911c7d4e044f)`()` | get max width and max height of all pages.
`public virtual `[`RDPDFPage`](RDPDFPage.md)` * `[`page:`](RDPDFDoc.md#interfaceRDPDFDoc_1a76ff07ec5014e14637308c70ce9f46d6)`(int pageno)` | get a Page object for page NO.
`public virtual float `[`pageWidth:`](RDPDFDoc.md#interfaceRDPDFDoc_1ad4d9a1409605e4fb5ff44d12d0a40f84)`(int pageno)` | get page width by page NO.
`public virtual float `[`pageHeight:`](RDPDFDoc.md#interfaceRDPDFDoc_1a8c200499b20a4c53dbce51874fd406c7)`(int pageno)` | get page height by page NO.
`public virtual NSString * `[`pageLabel:`](RDPDFDoc.md#interfaceRDPDFDoc_1a982cccbac1305bc9c5fd653d749db9e1)`(int pageno)` | get label of page
`public virtual `[`RDPDFOutline`](RDPDFOutline.md)` * `[`rootOutline`](RDPDFDoc.md#interfaceRDPDFDoc_1a61dda66ecf40f75576a9f44e9be14fc4)`()` | get first root outline item.
`public virtual bool `[`newRootOutline:label:pageno:`](RDPDFDoc.md#interfaceRDPDFDoc_1adab0450c68378c18b85b1a8e0e6a07cd)`(NSString *,int,float top)` | new a root outline to document, it insert first root outline to Document.
`public virtual `[`RDPDFDocFont`](RDPDFDocFont.md)` * `[`newFontCID:name:`](RDPDFDoc.md#interfaceRDPDFDoc_1a0cbe8f03109eb10a30cf12a28e017638)`(NSString *,int style)` | create a font object, used to write texts.
`public virtual `[`RDPDFDocGState`](RDPDFDocGState.md)` * `[`newGState`](RDPDFDoc.md#interfaceRDPDFDoc_1ad7331d2257980bb8177ff63ef61b3e25)`()` | create a ExtGraphicState object, used to set alpha values.
`public virtual `[`RDPDFDocForm`](RDPDFDocForm.md)` * `[`newForm`](RDPDFDoc.md#interfaceRDPDFDoc_1a710a3961b19ae39936d840bf704b9f1c)`()` | new a form from Document level.
`public virtual `[`RDPDFPage`](RDPDFPage.md)` * `[`newPage:pageno:w:`](RDPDFDoc.md#interfaceRDPDFDoc_1a92a2c9c2baeb424ddc5e5dc4fbad379e)`(int,float,float h)` | insert a page to Document if pageno >= page_count, it do same as append.
`public virtual `[`RDPDFImportCtx`](RDPDFImportCtx.md)` * `[`newImportCtx:`](RDPDFDoc.md#interfaceRDPDFDoc_1a93790fc6b4c63d6e8bbd15cd46b3cd6d)`(`[`RDPDFDoc`](RDPDFDoc.md)` * src_doc)` | Start import operations, import page from src a premium license is required for this method.
`public virtual bool `[`movePage:pageno1:`](RDPDFDoc.md#interfaceRDPDFDoc_1a42c5b378b35fde744c15d9b84d8587e0)`(int,int pageno2)` | move the page to other position.
`public virtual bool `[`removePage:`](RDPDFDoc.md#interfaceRDPDFDoc_1a713d3d0e3122c1c4badd998c082229ac)`(int pageno)` | remove page by page NO.
`public virtual `[`RDPDFDocImage`](RDPDFDocImage.md)` * `[`newImage:img:`](RDPDFDoc.md#interfaceRDPDFDoc_1a03ecb20131f2f3a647dda9d009a0ea03)`(CGImageRef,bool has_alpha)` | create an image from CGImageRef Bitmap object.
`public virtual `[`RDPDFDocImage`](RDPDFDocImage.md)` * `[`newImage2:img:`](RDPDFDoc.md#interfaceRDPDFDoc_1a96c68f399684e2f041a8ff711d55904b)`(CGImageRef,unsigned int matte)` | create an image from CGImageRef Bitmap object.
`public virtual `[`RDPDFDocImage`](RDPDFDocImage.md)` * `[`newImageJPEG:`](RDPDFDoc.md#interfaceRDPDFDoc_1a007dfc0d25a8625d6a9eed3eb91a7479)`(NSString * path)` | create an image from JPEG/JPG file.
`public virtual `[`RDPDFDocImage`](RDPDFDocImage.md)` * `[`newImageJPX:`](RDPDFDoc.md#interfaceRDPDFDoc_1a13eef565ff5211458a28298f45331df1)`(NSString * path)` | create an image from JPX/JPEG 2k file.
`protected `[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)` `[`m_doc`](RDPDFDoc.md#interfaceRDPDFDoc_1a8738d684647465862ac2081b9be11e91) | 

## Members

#### `{property} `[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)` `[`handle`](RDPDFDoc.md#interfaceRDPDFDoc_1a88e6033c3973113d73781cd34faf191a) {#interfaceRDPDFDoc_1a88e6033c3973113d73781cd34faf191a}

#### `public virtual int `[`open:path:`](RDPDFDoc.md#interfaceRDPDFDoc_1ade2ea87020a263a55d985ae83cbaf905)`(NSString *,NSString * password)` {#interfaceRDPDFDoc_1ade2ea87020a263a55d985ae83cbaf905}

open document.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `path` PDF file to be open. 

* `password` password or null if not need password. 

#### Returns
error code: 0:succeeded, and continue -1:need input password -2:unknown encryption -3:damaged or invalid format -10:access denied or invalid file path others:unknown error

#### `public virtual int `[`openMem:data:data_size:`](RDPDFDoc.md#interfaceRDPDFDoc_1a05f7c93fe06757cfe349dde1bdcb7627)`(void *,int,NSString * password)` {#interfaceRDPDFDoc_1a05f7c93fe06757cfe349dde1bdcb7627}

open document in memory.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `data` data for whole PDF file in byte array. developers should retain array data, till document closed. 

* `data_size` data array length 

* `password` password or null. 

#### Returns
error code: 0:succeeded, and continue -1:need input password -2:unknown encryption -3:damaged or invalid format -10:access denied or invalid file path others:unknown error

#### `public virtual int `[`openStream:stream:`](RDPDFDoc.md#interfaceRDPDFDoc_1adee25f438a802042bebd3aab162970d8)`(id< `[`PDFStream`](#protocolPDFStream-p)` >,NSString * password)` {#interfaceRDPDFDoc_1adee25f438a802042bebd3aab162970d8}

open document from stream.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `stream` [PDFStream](#protocolPDFStream-p) object. 

* `password` password or null. 

#### Returns
error code: 0:succeeded, and continue -1:need input password -2:unknown encryption -3:damaged or invalid format -10:access denied or invalid file path others:unknown error

#### `public virtual int `[`openWithCert:path:cert_file:`](RDPDFDoc.md#interfaceRDPDFDoc_1ad8a6d418cea5e3971d075970f87a7317)`(NSString *,NSString *,NSString * password)` {#interfaceRDPDFDoc_1ad8a6d418cea5e3971d075970f87a7317}

open PDF and decrypt PDF using public-key.

this feature only enabled on signed feature version. which native libs has bigger size. 
#### Parameters
* `path` PDF file path 

* `cert_file` a cert file like .p12 or .pfx file, DER encoded cert file. 

* `password` password to open cert file. 

#### Returns
error code: 0:succeeded, and continue -1:need input password -2:unknown encryption -3:damaged or invalid format -10:access denied or invalid file path others:unknown error

#### `public virtual int `[`openMemWithCert:data:data_size:cert_file:`](RDPDFDoc.md#interfaceRDPDFDoc_1a1228890a0274701f96df373479d33e47)`(void *,int,NSString *,NSString * password)` {#interfaceRDPDFDoc_1a1228890a0274701f96df373479d33e47}

open document from memory and decrypt PDF using public-key.

this feature only enabled on signed feature version. which native libs has bigger size. 
#### Parameters
* `data` data for whole PDF file in byte array. developers should retain array data, till document closed. 

* `data_size` data array length 

* `cert_file` a cert file like .p12 or .pfx file, DER encoded cert file. 

* `password` password to open cert file. 

#### Returns
error code: 0:succeeded, and continue -1:need input password -2:unknown encryption -3:damaged or invalid format -10:access denied or invalid file path others:unknown error

#### `public virtual int `[`openStreamWithCert:stream:cert_file:`](RDPDFDoc.md#interfaceRDPDFDoc_1a9c575391b70822d1dd480985c5de8cbc)`(id< `[`PDFStream`](#protocolPDFStream-p)` >,NSString *,NSString * password)` {#interfaceRDPDFDoc_1a9c575391b70822d1dd480985c5de8cbc}

open document from stream and decrypt PDF using public-key.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `stream` [PDFStream](#protocolPDFStream-p) object. 

* `password` password or null. 

* `cert_file` a cert file like .p12 or .pfx file, DER encoded cert file. 

#### Returns
err error code: 0:succeeded, and continue -1:need input password -2:unknown encryption -3:damaged or invalid format -10:access denied or invalid file path others:unknown error

#### `public virtual int `[`getLinearizedStatus`](RDPDFDoc.md#interfaceRDPDFDoc_1a00b0594191d0a027d924c5b13fb8ef02)`()` {#interfaceRDPDFDoc_1a00b0594191d0a027d924c5b13fb8ef02}

get linearizied status.

#### Returns
0: linearized header not loaded or no linearized header.(if setOpenFlag(0); cause always return 0) 1: there is linearized header, but linearized entry checked as failed. 2: there is linearized header, linearized entry checked succeeded, but hint table is damaged.* linearized header loaded succeeded.

#### `public virtual int `[`create:`](RDPDFDoc.md#interfaceRDPDFDoc_1a364fe4da284bbb1fe96a791bdec39b56)`(NSString * path)` {#interfaceRDPDFDoc_1a364fe4da284bbb1fe96a791bdec39b56}

create a empty PDF document

#### Parameters
* `path` path to create 

#### Returns
0 or less than 0 means failed, same as Open.

#### `public virtual `[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceGetRef`](RDPDFDoc.md#interfaceRDPDFDoc_1af6d04e13c0e551031421d4979402867b)`()` {#interfaceRDPDFDoc_1af6d04e13c0e551031421d4979402867b}

advanced function to get reference of catalog object(root object of PDF).

this method require premium license. 
#### Returns
PDF cross reference to new object, using RDPDFDoc.advanceGetObj to get Object data.

#### `public virtual void `[`advanceReload`](RDPDFDoc.md#interfaceRDPDFDoc_1a5591210b350fa8d29b7258a2bdd0624b)`()` {#interfaceRDPDFDoc_1a5591210b350fa8d29b7258a2bdd0624b}

advanced function to reload document objects.

this method require premium license. all pages object return from RDPDFDoc.Page() shall not available, after this method invoked.

#### `public virtual `[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewFlateStream:source:`](RDPDFDoc.md#interfaceRDPDFDoc_1a0bb1293175d3eeb8a278bb61db3b20e7)`(const unsigned char *,int len)` {#interfaceRDPDFDoc_1a0bb1293175d3eeb8a278bb61db3b20e7}

advanced function to create a stream using zflate compression(zlib).

stream byte contents can't modified, once created. the byte contents shall auto compress and encrypt by native library. this method require premium license, and need RDPDFDoc.setCache() invoked. 
#### Parameters
* `source` source data 

* `len` source length 

#### Returns
PDF cross reference to new object, using advanceGetObj to get Object data.

#### `public virtual `[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewRawStream:source:`](RDPDFDoc.md#interfaceRDPDFDoc_1a7807f27a5a25ce9fd816c5d3ca32dce2)`(const unsigned char *,int len)` {#interfaceRDPDFDoc_1a7807f27a5a25ce9fd816c5d3ca32dce2}

advanced function to create a stream using raw data.

if u pass compressed data to this method, u shall modify dictionary of this stream. like "Filter" and other item from dictionary. the byte contents shall auto encrypt by native library, if document if encrypted. this method require premium license, and need RDPDFDoc.setCache() invoked. 
#### Parameters
* `source` source data 

* `len` source length 

#### Returns
PDF cross reference to new object, using advanceGetObj to get Object data.

#### `public virtual `[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewIndirectObj`](RDPDFDoc.md#interfaceRDPDFDoc_1aa7ac492b4735651e6825c0d4a10e8f56)`()` {#interfaceRDPDFDoc_1aa7ac492b4735651e6825c0d4a10e8f56}

advanced function to create an empty indirect object to edit.

this method require premium license. 
#### Returns
PDF cross reference to new object, using advanceGetObj to get Object data.

#### `public virtual `[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` `[`advanceNewIndirectObjAndCopy:`](RDPDFDoc.md#interfaceRDPDFDoc_1ae7fed90c494232b887c38cf742d4aba7)`(`[`RDPDFObj`](RDPDFObj.md)` * obj)` {#interfaceRDPDFDoc_1ae7fed90c494232b887c38cf742d4aba7}

advanced function to create an indirect object, and then copy source object to this indirect object.

this method require premium license. 
#### Parameters
* `obj` source object to be copied. 

#### Returns
PDF cross reference to new object, using advanceGetObj to get Object data.

#### `public virtual `[`RDPDFObj`](RDPDFObj.md)` * `[`advanceGetObj:`](RDPDFDoc.md#interfaceRDPDFDoc_1a4cededbafa0b37e028a51f5a84afc39a)`(`[`PDF_OBJ_REF`](#PDFIOS_8h_1a88c94539333ee32c7cca4529a59fe64e)` ref)` {#interfaceRDPDFDoc_1a4cededbafa0b37e028a51f5a84afc39a}

advanced function to get object from Document to edit.

this method require premium license. 
#### Parameters
* `ref` PDF cross reference ID, which got from: [advanceNewIndirectObj](RDPDFDoc.md#interfaceRDPDFDoc_1aa7ac492b4735651e6825c0d4a10e8f56) RDPDFDoc.advanceNewFlateStream() RDPDFDoc.advanceNewRawStream() 

#### Returns
PDF Object or null.

#### `public virtual bool `[`setCache:`](RDPDFDoc.md#interfaceRDPDFDoc_1af2685a6bf37a5fda4fdf9433e288db10)`(NSString * path)` {#interfaceRDPDFDoc_1af2685a6bf37a5fda4fdf9433e288db10}

set cache file to PDF.

a professional or premium license is required for this method. 
#### Parameters
* `path` a path to save some temporary data, compressed images and so on 

#### Returns
true or false

#### `public virtual bool `[`setPageRotate:pageno:`](RDPDFDoc.md#interfaceRDPDFDoc_1a580567efffa04da6bede9e81c683bd85)`(int,int degree)` {#interfaceRDPDFDoc_1a580567efffa04da6bede9e81c683bd85}

set page rotate.

a premium license is required for this method. 
#### Parameters
* `pageno` 0 based page NO. 

* `degree` rotate angle in degree, must be 90 * n. 

#### Returns
true or false

#### `public virtual bool `[`runJS:js:`](RDPDFDoc.md#interfaceRDPDFDoc_1ab2bb3a72afb64df853e2bdc9791c0650)`(NSString *,id< `[`PDFJSDelegate`](#protocolPDFJSDelegate-p)` > del)` {#interfaceRDPDFDoc_1ab2bb3a72afb64df853e2bdc9791c0650}

run javascript, NOTICE:considering some complex js, this method is not thread-safe.

this method require premium license, it always return false if using other license type. 
#### Parameters
* `js` javascript string, can't be null. 

* `del` delegate for javascript running, can't be null. 

#### Returns
if js or del is null, or no premium license actived, return false. if success running, return true. otherwise, an exception shall throw to java.

#### `public virtual int `[`verifySign:`](RDPDFDoc.md#interfaceRDPDFDoc_1a483e3777f2c67ac560a78794dcad0482)`(`[`RDPDFSign`](RDPDFSign.md)` * sign)` {#interfaceRDPDFDoc_1a483e3777f2c67ac560a78794dcad0482}

verify the signature a premium license is required for this method.

#### Parameters
* `sign` signature object from getSign() 

#### Returns
0 if verify OK, others are error.

#### `public virtual bool `[`canSave`](RDPDFDoc.md#interfaceRDPDFDoc_1ab67977afb0f89e391463deeb6d3b2097)`()` {#interfaceRDPDFDoc_1ab67977afb0f89e391463deeb6d3b2097}

check if document can be modified or saved.

this always return false, if no license actived. 
#### Returns
true or false.

#### `public virtual bool `[`isEncrypted`](RDPDFDoc.md#interfaceRDPDFDoc_1a8f9949a1105d58a3deb97481dd0666be)`()` {#interfaceRDPDFDoc_1a8f9949a1105d58a3deb97481dd0666be}

is document encrypted?

#### Returns
true or false.

#### `public virtual int `[`getEmbedFileCount`](RDPDFDoc.md#interfaceRDPDFDoc_1aa549f9690af4720bc447ac0299e3b2c4)`()` {#interfaceRDPDFDoc_1aa549f9690af4720bc447ac0299e3b2c4}

get embed files count, for document level.

this method require premium license, it always return 0 if using other license type. 
#### Returns
embed files count

#### `public virtual NSString * `[`getEmbedFileName:`](RDPDFDoc.md#interfaceRDPDFDoc_1aca4855286c424840ccd156f724c636eb)`(int idx)` {#interfaceRDPDFDoc_1aca4855286c424840ccd156f724c636eb}

get name of embed file.

#### Parameters
* `idx` range in [0, [getEmbedFileCount](RDPDFDoc.md#interfaceRDPDFDoc_1aa549f9690af4720bc447ac0299e3b2c4)] 

#### Returns
name of embed file

#### `public virtual NSString * `[`getEmbedFileDesc:`](RDPDFDoc.md#interfaceRDPDFDoc_1a6f93d468c46f41befd23a5b19638b05f)`(int idx)` {#interfaceRDPDFDoc_1a6f93d468c46f41befd23a5b19638b05f}

get Description of embed file.

#### Parameters
* `idx` range in [0, [getEmbedFileCount](RDPDFDoc.md#interfaceRDPDFDoc_1aa549f9690af4720bc447ac0299e3b2c4)] 

#### Returns
Description of embed file

#### `public virtual bool `[`getEmbedFileData:idx:`](RDPDFDoc.md#interfaceRDPDFDoc_1abed0ad48680a285372c15d4cf03108a8)`(int,NSString * path)` {#interfaceRDPDFDoc_1abed0ad48680a285372c15d4cf03108a8}

get embed file data, and save to save_path

#### Parameters
* `idx` range in [0, [getEmbedFileCount](RDPDFDoc.md#interfaceRDPDFDoc_1aa549f9690af4720bc447ac0299e3b2c4)] 

* `path` absolute path to save embed file. 

#### Returns
true or false.

#### `public virtual int `[`getJSCount`](RDPDFDoc.md#interfaceRDPDFDoc_1a9edc0e3c7c77c0cfdb95a345790706fd)`()` {#interfaceRDPDFDoc_1a9edc0e3c7c77c0cfdb95a345790706fd}

get java script count, for document level.

this method require premium license, it always return 0 if using other license type. 
#### Returns
count

#### `public virtual NSString * `[`getJSName:`](RDPDFDoc.md#interfaceRDPDFDoc_1ae8b9798fa25d58249e5a42d6c3f279f7)`(int idx)` {#interfaceRDPDFDoc_1ae8b9798fa25d58249e5a42d6c3f279f7}

get name of javascript.

#### Parameters
* `idx` range in [0, [getJSCount](RDPDFDoc.md#interfaceRDPDFDoc_1a9edc0e3c7c77c0cfdb95a345790706fd)] 

#### Returns
name of javascript

#### `public virtual NSString * `[`getJS:`](RDPDFDoc.md#interfaceRDPDFDoc_1a42a32a2e860962ead0dd4431b1c89033)`(int idx)` {#interfaceRDPDFDoc_1a42a32a2e860962ead0dd4431b1c89033}

get javascript.

#### Parameters
* `idx` range in [0, [getJSCount](RDPDFDoc.md#interfaceRDPDFDoc_1a9edc0e3c7c77c0cfdb95a345790706fd)] 

#### Returns
javascript string

#### `public virtual NSString * `[`exportForm`](RDPDFDoc.md#interfaceRDPDFDoc_1abeda910426dcf5042dbbb485756b34bd)`()` {#interfaceRDPDFDoc_1abeda910426dcf5042dbbb485756b34bd}

export form data as xml string.

this method require premium license. 
#### Returns
xml string or null.

#### `public virtual NSString * `[`getXMP`](RDPDFDoc.md#interfaceRDPDFDoc_1abd9044c2a841d53dcbdf1626160417e5)`()` {#interfaceRDPDFDoc_1abd9044c2a841d53dcbdf1626160417e5}

get XMP string from document.

#### Returns
null or XML string.

#### `public virtual bool `[`setXMP:`](RDPDFDoc.md#interfaceRDPDFDoc_1a59c4135c723014f10876015eac443060)`(NSString * xmp)` {#interfaceRDPDFDoc_1a59c4135c723014f10876015eac443060}

set XMP string from document.

this method require premium license. 
#### Parameters
* `xmp` xmp string to set. 

#### Returns
true or false.

#### `public virtual bool `[`save`](RDPDFDoc.md#interfaceRDPDFDoc_1a369074d7544726e18fe6b434625a1fe4)`()` {#interfaceRDPDFDoc_1a369074d7544726e18fe6b434625a1fe4}

save the document.

this always return false, if no license actived or standard license actived. 
#### Returns
true or false

#### `public virtual bool `[`saveAs:dst:`](RDPDFDoc.md#interfaceRDPDFDoc_1a74973cc1ef385f2114c06432c0c91b4b)`(NSString *,bool rem_sec)` {#interfaceRDPDFDoc_1a74973cc1ef385f2114c06432c0c91b4b}

save as the document to another file.

it remove any security information. this always return false, if no license actived or standard license actived. 
#### Parameters
* `dst` path to save. 

* `rem_sec` to remove security handler. 

#### Returns
true or false.

#### `public virtual bool `[`encryptAs:dst:upswd:opswd:perm:method:`](RDPDFDoc.md#interfaceRDPDFDoc_1a3266c3717ef4ea1bb347459e80e0b03f)`(NSString *,NSString *,NSString *,int,int,unsigned char * fid)` {#interfaceRDPDFDoc_1a3266c3717ef4ea1bb347459e80e0b03f}

encrypt PDF file as another file.

this function require premium license.

#### Parameters
* `dst` full path to save. 

* `upswd` user password. 

* `opswd` owner password. 

* `perm` permission to set, see PDF reference or [Document_getPermission()](#PDFIOS_8h_1a27d5541c77d9c59400d5bdeab15d2eca). 

* `method` reserved. 

* `fid` file ID to be set. must be 32 bytes long. 

#### Returns
true or false.

#### `public virtual NSString * `[`meta:`](RDPDFDoc.md#interfaceRDPDFDoc_1a3c5ad1efc810bcfedfe306b2df15f5aa)`(NSString * tag)` {#interfaceRDPDFDoc_1a3c5ad1efc810bcfedfe306b2df15f5aa}

get meta data for document.

#### Parameters
* `tag` Predefined values:"Title", "Author", "Subject", "Keywords", "Creator", "Producer", "CreationDate", "ModDate". or you can pass any key that self-defined. 

#### Returns
Meta string value, or null.

#### `public virtual bool `[`setMeta:tag:`](RDPDFDoc.md#interfaceRDPDFDoc_1a7bd59c43063f32504ca1b57f0b43a132)`(NSString *,NSString * val)` {#interfaceRDPDFDoc_1a7bd59c43063f32504ca1b57f0b43a132}

set meta data for document.

this method valid only in premium version. 
#### Parameters
* `tag` Predefined values:"Title", "Author", "Subject", "Keywords", "Creator", "Producer", "CreationDate", "ModDate". or you can pass any key that self-defined. 

* `val` string value. 

#### Returns
true or false.

#### `public virtual bool `[`PDFID:`](RDPDFDoc.md#interfaceRDPDFDoc_1aa6d822e8920f61215f3fd54f8bdc271d)`(unsigned char * buf)` {#interfaceRDPDFDoc_1aa6d822e8920f61215f3fd54f8bdc271d}

get ID of PDF file.

#### Parameters
* `buf` receive 32 bytes as PDF ID, must be 32 bytes long. 

#### Returns
true or false.

#### `public virtual int `[`pageCount`](RDPDFDoc.md#interfaceRDPDFDoc_1aef5e6695157771d5664ad4e3e0b6eee9)`()` {#interfaceRDPDFDoc_1aef5e6695157771d5664ad4e3e0b6eee9}

get pages count.

#### Returns
pages count.

#### `public virtual `[`PDF_SIZE`](PDF_SIZE.md)` `[`getPagesMaxSize`](RDPDFDoc.md#interfaceRDPDFDoc_1a1ca8c7c0a5137a053589911c7d4e044f)`()` {#interfaceRDPDFDoc_1a1ca8c7c0a5137a053589911c7d4e044f}

get max width and max height of all pages.

#### Returns
2 elements container width and height values, or null if failed.

#### `public virtual `[`RDPDFPage`](RDPDFPage.md)` * `[`page:`](RDPDFDoc.md#interfaceRDPDFDoc_1a76ff07ec5014e14637308c70ce9f46d6)`(int pageno)` {#interfaceRDPDFDoc_1a76ff07ec5014e14637308c70ce9f46d6}

get a Page object for page NO.

#### Parameters
* `pageno` 0 based page NO. range:[0, [pageCount](RDPDFDoc.md#interfaceRDPDFDoc_1aef5e6695157771d5664ad4e3e0b6eee9)-1] 

#### Returns
Page object

#### `public virtual float `[`pageWidth:`](RDPDFDoc.md#interfaceRDPDFDoc_1ad4d9a1409605e4fb5ff44d12d0a40f84)`(int pageno)` {#interfaceRDPDFDoc_1ad4d9a1409605e4fb5ff44d12d0a40f84}

get page width by page NO.

#### Parameters
* `pageno` 0 based page NO. range:[0, [pageCount](RDPDFDoc.md#interfaceRDPDFDoc_1aef5e6695157771d5664ad4e3e0b6eee9)-1] 

#### Returns
width value.

#### `public virtual float `[`pageHeight:`](RDPDFDoc.md#interfaceRDPDFDoc_1a8c200499b20a4c53dbce51874fd406c7)`(int pageno)` {#interfaceRDPDFDoc_1a8c200499b20a4c53dbce51874fd406c7}

get page height by page NO.

#### Parameters
* `pageno` 0 based page NO. range:[0, [pageCount](RDPDFDoc.md#interfaceRDPDFDoc_1aef5e6695157771d5664ad4e3e0b6eee9)-1] 

#### Returns
height value.

#### `public virtual NSString * `[`pageLabel:`](RDPDFDoc.md#interfaceRDPDFDoc_1a982cccbac1305bc9c5fd653d749db9e1)`(int pageno)` {#interfaceRDPDFDoc_1a982cccbac1305bc9c5fd653d749db9e1}

get label of page

#### Parameters
* `pageno` 0 based page index number 

#### Returns
json string or pure text. for json: name is style name of number. for example: {"D":2} is "2" {"R":3} is "III" {"r":4} is "iv" {"A":5} is "E" {"a":6} is "f" for pure text: the text is the label.

#### `public virtual `[`RDPDFOutline`](RDPDFOutline.md)` * `[`rootOutline`](RDPDFDoc.md#interfaceRDPDFDoc_1a61dda66ecf40f75576a9f44e9be14fc4)`()` {#interfaceRDPDFDoc_1a61dda66ecf40f75576a9f44e9be14fc4}

get first root outline item.

#### Returns
handle value of first root outline item. or null if no outlines.

#### `public virtual bool `[`newRootOutline:label:pageno:`](RDPDFDoc.md#interfaceRDPDFDoc_1adab0450c68378c18b85b1a8e0e6a07cd)`(NSString *,int,float top)` {#interfaceRDPDFDoc_1adab0450c68378c18b85b1a8e0e6a07cd}

new a root outline to document, it insert first root outline to Document.

the old first root outline, shall be next of this outline. 
#### Parameters
* `label` label to display 

* `pageno` pageno to jump 

* `top` y position in PDF coordinate 

#### Returns
true or false

#### `public virtual `[`RDPDFDocFont`](RDPDFDocFont.md)` * `[`newFontCID:name:`](RDPDFDoc.md#interfaceRDPDFDoc_1a0cbe8f03109eb10a30cf12a28e017638)`(NSString *,int style)` {#interfaceRDPDFDoc_1a0cbe8f03109eb10a30cf12a28e017638}

create a font object, used to write texts.

a premium license is required for this method. 
#### Parameters
* `name` font name exists in font list. using Global.getFaceCount(), Global.getFaceName() to enumerate fonts. 

* `style` (style&1) means bold (style&2) means Italic (style&8) means embed (style&16) means vertical writing, mostly used in Asia fonts. 

#### Returns
DocFont object or null is failed.

#### `public virtual `[`RDPDFDocGState`](RDPDFDocGState.md)` * `[`newGState`](RDPDFDoc.md#interfaceRDPDFDoc_1ad7331d2257980bb8177ff63ef61b3e25)`()` {#interfaceRDPDFDoc_1ad7331d2257980bb8177ff63ef61b3e25}

create a ExtGraphicState object, used to set alpha values.

a premium license is required for this method. 
#### Returns
DocGState object or null.

#### `public virtual `[`RDPDFDocForm`](RDPDFDocForm.md)` * `[`newForm`](RDPDFDoc.md#interfaceRDPDFDoc_1a710a3961b19ae39936d840bf704b9f1c)`()` {#interfaceRDPDFDoc_1a710a3961b19ae39936d840bf704b9f1c}

new a form from Document level.

this method require RDPDFDoc.setCache invoked. 
#### Returns
DocForm object or null.

#### `public virtual `[`RDPDFPage`](RDPDFPage.md)` * `[`newPage:pageno:w:`](RDPDFDoc.md#interfaceRDPDFDoc_1a92a2c9c2baeb424ddc5e5dc4fbad379e)`(int,float,float h)` {#interfaceRDPDFDoc_1a92a2c9c2baeb424ddc5e5dc4fbad379e}

insert a page to Document if pageno >= page_count, it do same as append.

otherwise, insert to pageno. a premium license is required for this method. 
#### Parameters
* `pageno` 0 based page NO. 

* `w` page width in PDF coordinate 

* `h` page height in PDF coordinate 

#### Returns
Page object or null means failed.

#### `public virtual `[`RDPDFImportCtx`](RDPDFImportCtx.md)` * `[`newImportCtx:`](RDPDFDoc.md#interfaceRDPDFDoc_1a93790fc6b4c63d6e8bbd15cd46b3cd6d)`(`[`RDPDFDoc`](RDPDFDoc.md)` * src_doc)` {#interfaceRDPDFDoc_1a93790fc6b4c63d6e8bbd15cd46b3cd6d}

Start import operations, import page from src a premium license is required for this method.

you shall maintenance the source Document object until all pages are imported and ImportContext.Destroy() invoked. 
#### Parameters
* `src_doc` source Document object that opened. 

#### Returns
a context object used in ImportPage.

#### `public virtual bool `[`movePage:pageno1:`](RDPDFDoc.md#interfaceRDPDFDoc_1a42c5b378b35fde744c15d9b84d8587e0)`(int,int pageno2)` {#interfaceRDPDFDoc_1a42c5b378b35fde744c15d9b84d8587e0}

move the page to other position.

a premium license is required for this method. 
#### Parameters
* `pageno1` page NO, move from 

* `pageno2` page NO, move to 

#### Returns
true or false

#### `public virtual bool `[`removePage:`](RDPDFDoc.md#interfaceRDPDFDoc_1a713d3d0e3122c1c4badd998c082229ac)`(int pageno)` {#interfaceRDPDFDoc_1a713d3d0e3122c1c4badd998c082229ac}

remove page by page NO.

a premium license is required for this method. 
#### Parameters
* `pageno` 0 based page NO. 

#### Returns
true or false

#### `public virtual `[`RDPDFDocImage`](RDPDFDocImage.md)` * `[`newImage:img:`](RDPDFDoc.md#interfaceRDPDFDoc_1a03ecb20131f2f3a647dda9d009a0ea03)`(CGImageRef,bool has_alpha)` {#interfaceRDPDFDoc_1a03ecb20131f2f3a647dda9d009a0ea03}

create an image from CGImageRef Bitmap object.

#### Parameters
* `img` CGImageRef Bitmap object 

* `has_alpha` generate alpha channel information? 

#### Returns
[RDPDFDocImage](RDPDFDocImage.md) object or null.

#### `public virtual `[`RDPDFDocImage`](RDPDFDocImage.md)` * `[`newImage2:img:`](RDPDFDoc.md#interfaceRDPDFDoc_1a96c68f399684e2f041a8ff711d55904b)`(CGImageRef,unsigned int matte)` {#interfaceRDPDFDoc_1a96c68f399684e2f041a8ff711d55904b}

create an image from CGImageRef Bitmap object.

this method will generate an image with alpha channel. 
#### Parameters
* `img` CGImageRef Bitmap object 

* `matte` matte value. 

#### Returns
[RDPDFDocImage](RDPDFDocImage.md) object or null.

#### `public virtual `[`RDPDFDocImage`](RDPDFDocImage.md)` * `[`newImageJPEG:`](RDPDFDoc.md#interfaceRDPDFDoc_1a007dfc0d25a8625d6a9eed3eb91a7479)`(NSString * path)` {#interfaceRDPDFDoc_1a007dfc0d25a8625d6a9eed3eb91a7479}

create an image from JPEG/JPG file.

supported image color space: GRAY RGB CMYK a professional or premium license is required for this method. 
#### Parameters
* `path` path to JPEG file. 

#### Returns
DocImage object or null.

#### `public virtual `[`RDPDFDocImage`](RDPDFDocImage.md)` * `[`newImageJPX:`](RDPDFDoc.md#interfaceRDPDFDoc_1a13eef565ff5211458a28298f45331df1)`(NSString * path)` {#interfaceRDPDFDoc_1a13eef565ff5211458a28298f45331df1}

create an image from JPX/JPEG 2k file.

a professional or premium license is required for this method. 
#### Parameters
* `path` path to JPX file. 

#### Returns
DocImage object or null.

#### `protected `[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)` `[`m_doc`](RDPDFDoc.md#interfaceRDPDFDoc_1a8738d684647465862ac2081b9be11e91) {#interfaceRDPDFDoc_1a8738d684647465862ac2081b9be11e91}

