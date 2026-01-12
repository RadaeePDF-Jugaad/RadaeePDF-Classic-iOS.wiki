# class `RDPDFDocForm` {#interfaceRDPDFDocForm}

```
class RDPDFDocForm
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_DOC_FORM`](#PDFIOS_8h_1a319ff9b03d6c40d78b47fc655cc9a40b)` `[`handle`](RDPDFDocForm.md#interfaceRDPDFDocForm_1af981907ae2ebf5d3f0e8fd6452035891) | 
`public virtual id `[`init:doc:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a6c1178ef1c161c8b40eff5fa9a07c0f1)`(`[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)`,`[`PDF_DOC_FORM`](#PDFIOS_8h_1a319ff9b03d6c40d78b47fc655cc9a40b)` handle)` | create a Form object.
`public virtual `[`PDF_PAGE_FONT`](#PDFIOS_8h_1a6b7a0c68465fa16be729a34c59036832)` `[`addResFont:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1add644756e2d1629604f2bfe22b494c4e)`(`[`RDPDFDocFont`](RDPDFDocFont.md)` * font)` | add font as resource of form.
`public virtual `[`PDF_PAGE_IMAGE`](#PDFIOS_8h_1a9968933247f14d1118f3918c60fc5f39)` `[`addResImage:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a664be7eb6984609b4759b76d18b76a41)`(`[`RDPDFDocImage`](RDPDFDocImage.md)` * img)` | add image as resource of form.
`public virtual `[`PDF_PAGE_GSTATE`](#PDFIOS_8h_1ac134312291cce8f04c3f1557fe69017b)` `[`addResGState:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a7d4e12ad0d24977d56ca7eff38d6a908)`(`[`RDPDFDocGState`](RDPDFDocGState.md)` * gs)` | add Graphic State as resource of form.
`public virtual `[`PDF_PAGE_FORM`](#PDFIOS_8h_1afa77239988edb4636c10c0e3b7043a6e)` `[`addResForm:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a75bc5a59f3839be3fc886ca4eb593d9e)`(`[`RDPDFDocForm`](RDPDFDocForm.md)` * form)` | add sub-form as resource of form.
`public virtual void `[`setContent:x:y:w:h:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a2124a64954b851a3e3d196f900ce06c4)`(float,float,float,float,`[`RDPDFPageContent`](RDPDFPageContent.md)` * content)` | set content of form, need a box defined in form the box define edge of form area, which PageContent object includes.
`public virtual void `[`setTransparency:isolate:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a7e2354ac50b0d3683b251e3ad85df208)`(bool,bool knockout)` | set this form as transparency.
`protected `[`PDF_DOC_FORM`](#PDFIOS_8h_1a319ff9b03d6c40d78b47fc655cc9a40b)` `[`m_handle`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a809c664ff824066c3f64cbdde370bdcd) | 
`protected `[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)` `[`m_doc`](RDPDFDocForm.md#interfaceRDPDFDocForm_1abd78a698a925b43355f0ab237f557bb3) | 

## Members

#### `{property} `[`PDF_DOC_FORM`](#PDFIOS_8h_1a319ff9b03d6c40d78b47fc655cc9a40b)` `[`handle`](RDPDFDocForm.md#interfaceRDPDFDocForm_1af981907ae2ebf5d3f0e8fd6452035891) {#interfaceRDPDFDocForm_1af981907ae2ebf5d3f0e8fd6452035891}

#### `public virtual id `[`init:doc:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a6c1178ef1c161c8b40eff5fa9a07c0f1)`(`[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)`,`[`PDF_DOC_FORM`](#PDFIOS_8h_1a319ff9b03d6c40d78b47fc655cc9a40b)` handle)` {#interfaceRDPDFDocForm_1a6c1178ef1c161c8b40eff5fa9a07c0f1}

create a Form object.

this method is not supplied for developers, but invoked inner.

#### Parameters
* `doc` Document handle. 

* `handle` GState handle.

#### `public virtual `[`PDF_PAGE_FONT`](#PDFIOS_8h_1a6b7a0c68465fa16be729a34c59036832)` `[`addResFont:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1add644756e2d1629604f2bfe22b494c4e)`(`[`RDPDFDocFont`](RDPDFDocFont.md)` * font)` {#interfaceRDPDFDocForm_1add644756e2d1629604f2bfe22b494c4e}

add font as resource of form.

a premium license is required for this method. 
#### Parameters
* `font` returned by Document_NewFontCID() 

#### Returns
resource handle

#### `public virtual `[`PDF_PAGE_IMAGE`](#PDFIOS_8h_1a9968933247f14d1118f3918c60fc5f39)` `[`addResImage:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a664be7eb6984609b4759b76d18b76a41)`(`[`RDPDFDocImage`](RDPDFDocImage.md)` * img)` {#interfaceRDPDFDocForm_1a664be7eb6984609b4759b76d18b76a41}

add image as resource of form.

a premium license is required for this method. 
#### Parameters
* `image` returned by Document_NewImage 

#### Returns
resource handle

#### `public virtual `[`PDF_PAGE_GSTATE`](#PDFIOS_8h_1ac134312291cce8f04c3f1557fe69017b)` `[`addResGState:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a7d4e12ad0d24977d56ca7eff38d6a908)`(`[`RDPDFDocGState`](RDPDFDocGState.md)` * gs)` {#interfaceRDPDFDocForm_1a7d4e12ad0d24977d56ca7eff38d6a908}

add Graphic State as resource of form.

a premium license is required for this method. 
#### Parameters
* `gs` returned by [Document_newGState()](#PDFIOS_8h_1a20285458d9c6a63313008b2d5147e933)

#### Returns
resource handle

#### `public virtual `[`PDF_PAGE_FORM`](#PDFIOS_8h_1afa77239988edb4636c10c0e3b7043a6e)` `[`addResForm:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a75bc5a59f3839be3fc886ca4eb593d9e)`(`[`RDPDFDocForm`](RDPDFDocForm.md)` * form)` {#interfaceRDPDFDocForm_1a75bc5a59f3839be3fc886ca4eb593d9e}

add sub-form as resource of form.

a premium license is required for this method. 
#### Parameters
* `form` destination form 

#### Returns
resource handle

#### `public virtual void `[`setContent:x:y:w:h:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a2124a64954b851a3e3d196f900ce06c4)`(float,float,float,float,`[`RDPDFPageContent`](RDPDFPageContent.md)` * content)` {#interfaceRDPDFDocForm_1a2124a64954b851a3e3d196f900ce06c4}

set content of form, need a box defined in form the box define edge of form area, which PageContent object includes.

#### Parameters
* `x` x of form's box 

* `y` y of form's box 

* `w` width of form's box 

* `h` height of form's box 

* `content` PageContent object.

#### `public virtual void `[`setTransparency:isolate:`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a7e2354ac50b0d3683b251e3ad85df208)`(bool,bool knockout)` {#interfaceRDPDFDocForm_1a7e2354ac50b0d3683b251e3ad85df208}

set this form as transparency.

#### Parameters
* `isolate` set to isolate, mostly are false. 

* `knockout` set to knockout, mostly are false.

#### `protected `[`PDF_DOC_FORM`](#PDFIOS_8h_1a319ff9b03d6c40d78b47fc655cc9a40b)` `[`m_handle`](RDPDFDocForm.md#interfaceRDPDFDocForm_1a809c664ff824066c3f64cbdde370bdcd) {#interfaceRDPDFDocForm_1a809c664ff824066c3f64cbdde370bdcd}

#### `protected `[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)` `[`m_doc`](RDPDFDocForm.md#interfaceRDPDFDocForm_1abd78a698a925b43355f0ab237f557bb3) {#interfaceRDPDFDocForm_1abd78a698a925b43355f0ab237f557bb3}

