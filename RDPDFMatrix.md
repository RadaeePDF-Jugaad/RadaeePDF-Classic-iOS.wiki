# class `RDPDFMatrix` {#interfaceRDPDFMatrix}

```
class RDPDFMatrix
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_MATRIX`](#PDFIOS_8h_1a474c2a90dd0cd4bf21ba8c06197c0c5b)` `[`handle`](RDPDFMatrix.md#interfaceRDPDFMatrix_1a60519fd3fa4f0c47eb69c1ce3cb9d0f3) | 
`public virtual id `[`init:scalex:scaley:orgx:`](RDPDFMatrix.md#interfaceRDPDFMatrix_1acb26bb9fa850669c09cb8b16d8dcd245)`(float,float,float,float orgy)` | create a Matrix object.
`public virtual id `[`init:xx:yx:xy:yy:x0:`](RDPDFMatrix.md#interfaceRDPDFMatrix_1accb7432458abccc89b3ecd2caa9ec38d)`(float,float,float,float,float,float y0)` | create a Matrix object.
`public virtual void `[`invert`](RDPDFMatrix.md#interfaceRDPDFMatrix_1a899d4d0e361eecd9ec5f999e83f4ce5f)`()` | 
`public virtual void `[`transformPath:`](RDPDFMatrix.md#interfaceRDPDFMatrix_1abc59d7e17b2085d10f8e56865fe4b9c2)`(`[`RDPDFPath`](RDPDFPath.md)` * path)` | 
`public virtual void `[`transformInk:`](RDPDFMatrix.md#interfaceRDPDFMatrix_1a531be7ad6de9fa535ddf697e8a16c5fe)`(`[`RDPDFInk`](RDPDFInk.md)` * ink)` | 
`public virtual void `[`transformRect:`](RDPDFMatrix.md#interfaceRDPDFMatrix_1a6227bf27bce556e273a177ef1bf1d112)`(`[`PDF_RECT`](PDF_RECT.md)` * rect)` | 
`public virtual void `[`transformPoint:`](RDPDFMatrix.md#interfaceRDPDFMatrix_1a820ac8697497ec4c8713a98806faf2e6)`(`[`PDF_POINT`](PDF_POINT.md)` * point)` | 
`protected `[`PDF_MATRIX`](#PDFIOS_8h_1a474c2a90dd0cd4bf21ba8c06197c0c5b)` `[`m_mat`](RDPDFMatrix.md#interfaceRDPDFMatrix_1a0539f5db7a6297c9081697f6ba8c9b83) | 

## Members

#### `{property} `[`PDF_MATRIX`](#PDFIOS_8h_1a474c2a90dd0cd4bf21ba8c06197c0c5b)` `[`handle`](RDPDFMatrix.md#interfaceRDPDFMatrix_1a60519fd3fa4f0c47eb69c1ce3cb9d0f3) {#interfaceRDPDFMatrix_1a60519fd3fa4f0c47eb69c1ce3cb9d0f3}

#### `public virtual id `[`init:scalex:scaley:orgx:`](RDPDFMatrix.md#interfaceRDPDFMatrix_1acb26bb9fa850669c09cb8b16d8dcd245)`(float,float,float,float orgy)` {#interfaceRDPDFMatrix_1acb26bb9fa850669c09cb8b16d8dcd245}

create a Matrix object.

formula like: x1 = x * sacalex + orgx; y1 = y * sacaley + orgy;

#### Parameters
* `scalex` scale value in x direction. 

* `scaley` scale value in y direction. 

* `orgx` orgin x. 

* `orgy` orgin y.

#### `public virtual id `[`init:xx:yx:xy:yy:x0:`](RDPDFMatrix.md#interfaceRDPDFMatrix_1accb7432458abccc89b3ecd2caa9ec38d)`(float,float,float,float,float,float y0)` {#interfaceRDPDFMatrix_1accb7432458abccc89b3ecd2caa9ec38d}

create a Matrix object.

formula like:
    x1 = x * xx + y * xy + x0;
    y1 = y * yy + x * yx + y0;

#### `public virtual void `[`invert`](RDPDFMatrix.md#interfaceRDPDFMatrix_1a899d4d0e361eecd9ec5f999e83f4ce5f)`()` {#interfaceRDPDFMatrix_1a899d4d0e361eecd9ec5f999e83f4ce5f}

#### `public virtual void `[`transformPath:`](RDPDFMatrix.md#interfaceRDPDFMatrix_1abc59d7e17b2085d10f8e56865fe4b9c2)`(`[`RDPDFPath`](RDPDFPath.md)` * path)` {#interfaceRDPDFMatrix_1abc59d7e17b2085d10f8e56865fe4b9c2}

#### `public virtual void `[`transformInk:`](RDPDFMatrix.md#interfaceRDPDFMatrix_1a531be7ad6de9fa535ddf697e8a16c5fe)`(`[`RDPDFInk`](RDPDFInk.md)` * ink)` {#interfaceRDPDFMatrix_1a531be7ad6de9fa535ddf697e8a16c5fe}

#### `public virtual void `[`transformRect:`](RDPDFMatrix.md#interfaceRDPDFMatrix_1a6227bf27bce556e273a177ef1bf1d112)`(`[`PDF_RECT`](PDF_RECT.md)` * rect)` {#interfaceRDPDFMatrix_1a6227bf27bce556e273a177ef1bf1d112}

#### `public virtual void `[`transformPoint:`](RDPDFMatrix.md#interfaceRDPDFMatrix_1a820ac8697497ec4c8713a98806faf2e6)`(`[`PDF_POINT`](PDF_POINT.md)` * point)` {#interfaceRDPDFMatrix_1a820ac8697497ec4c8713a98806faf2e6}

#### `protected `[`PDF_MATRIX`](#PDFIOS_8h_1a474c2a90dd0cd4bf21ba8c06197c0c5b)` `[`m_mat`](RDPDFMatrix.md#interfaceRDPDFMatrix_1a0539f5db7a6297c9081697f6ba8c9b83) {#interfaceRDPDFMatrix_1a0539f5db7a6297c9081697f6ba8c9b83}

