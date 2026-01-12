# class `RDPDFImportCtx` {#interfaceRDPDFImportCtx}

```
class RDPDFImportCtx
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual id `[`init:doc:`](RDPDFImportCtx.md#interfaceRDPDFImportCtx_1ad7cc669950fdadce86e8d91797fd4e66)`(``PDF_DOC``,``PDF_IMPORTCTX`` handle)` | 
`public virtual bool `[`import:src_no:`](RDPDFImportCtx.md#interfaceRDPDFImportCtx_1a26cae94b38c31b9482182df314cadbcc)`(int,int dst_no)` | import a page to dest document.
`protected ``PDF_DOC`` `[`m_doc`](RDPDFImportCtx.md#interfaceRDPDFImportCtx_1a8195eb9cbeea8b3fb6dd06d6979c74ce) | 
`protected ``PDF_IMPORTCTX`` `[`m_handle`](RDPDFImportCtx.md#interfaceRDPDFImportCtx_1afd7fc8cf42c233eef3d33029fb4bde05) | 

## Members

#### `public virtual id `[`init:doc:`](RDPDFImportCtx.md#interfaceRDPDFImportCtx_1ad7cc669950fdadce86e8d91797fd4e66)`(``PDF_DOC``,``PDF_IMPORTCTX`` handle)` {#interfaceRDPDFImportCtx_1ad7cc669950fdadce86e8d91797fd4e66}

#### `public virtual bool `[`import:src_no:`](RDPDFImportCtx.md#interfaceRDPDFImportCtx_1a26cae94b38c31b9482182df314cadbcc)`(int,int dst_no)` {#interfaceRDPDFImportCtx_1a26cae94b38c31b9482182df314cadbcc}

import a page to dest document.

a premium license is required for this method. 
#### Parameters
* `src_no` 0 based page NO. from source Document that passed to ImportStart. 

* `dst_no` 0 based page NO. to insert in dest document object. 

#### Returns
true or false.

#### `protected ``PDF_DOC`` `[`m_doc`](RDPDFImportCtx.md#interfaceRDPDFImportCtx_1a8195eb9cbeea8b3fb6dd06d6979c74ce) {#interfaceRDPDFImportCtx_1a8195eb9cbeea8b3fb6dd06d6979c74ce}

#### `protected ``PDF_IMPORTCTX`` `[`m_handle`](RDPDFImportCtx.md#interfaceRDPDFImportCtx_1afd7fc8cf42c233eef3d33029fb4bde05) {#interfaceRDPDFImportCtx_1afd7fc8cf42c233eef3d33029fb4bde05}

