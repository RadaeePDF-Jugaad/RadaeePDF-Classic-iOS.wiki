# class `RDPDFDocGState` {#interfaceRDPDFDocGState}

```
class RDPDFDocGState
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_DOC_GSTATE`](#PDFIOS_8h_1a46099e332c61032dddcb3c585cc9371c)` `[`handle`](RDPDFDocGState.md#interfaceRDPDFDocGState_1a50d7699214a7cd9e07be1efa048d484b) | 
`public virtual id `[`init:doc:`](RDPDFDocGState.md#interfaceRDPDFDocGState_1a8b4c2f6b12a264d4c0d0219d2bc14a5f)`(`[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)`,`[`PDF_DOC_GSTATE`](#PDFIOS_8h_1a46099e332c61032dddcb3c585cc9371c)` handle)` | create an Graphic State object.
`public virtual bool `[`setStrokeAlpha:`](RDPDFDocGState.md#interfaceRDPDFDocGState_1a9bbef20bb6523a81e450120308a43312)`(int alpha)` | set alpha value for stroke.
`public virtual bool `[`setFillAlpha:`](RDPDFDocGState.md#interfaceRDPDFDocGState_1abd45cd29309c9794fbfd0d75d2393be9)`(int alpha)` | set alpha value for fill.
`public virtual bool `[`setStrokeDash:dash:dash_cnt:`](RDPDFDocGState.md#interfaceRDPDFDocGState_1a12d4bb532adc12b0cb8d26c90d249372)`(const float *,int,float phase)` | set dash for stroke operation.
`public virtual bool `[`setBlendMode:`](RDPDFDocGState.md#interfaceRDPDFDocGState_1a38788b50e3dfb8386a313c2be52244e2)`(int bmode)` | set blend mode to graphic state.
`protected `[`PDF_DOC_GSTATE`](#PDFIOS_8h_1a46099e332c61032dddcb3c585cc9371c)` `[`m_handle`](RDPDFDocGState.md#interfaceRDPDFDocGState_1ae411875b97b2a5f70dc3e02eab437b58) | 
`protected `[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)` `[`m_doc`](RDPDFDocGState.md#interfaceRDPDFDocGState_1a41045badfcb70bd86090cb4009927b6f) | 

## Members

#### `{property} `[`PDF_DOC_GSTATE`](#PDFIOS_8h_1a46099e332c61032dddcb3c585cc9371c)` `[`handle`](RDPDFDocGState.md#interfaceRDPDFDocGState_1a50d7699214a7cd9e07be1efa048d484b) {#interfaceRDPDFDocGState_1a50d7699214a7cd9e07be1efa048d484b}

#### `public virtual id `[`init:doc:`](RDPDFDocGState.md#interfaceRDPDFDocGState_1a8b4c2f6b12a264d4c0d0219d2bc14a5f)`(`[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)`,`[`PDF_DOC_GSTATE`](#PDFIOS_8h_1a46099e332c61032dddcb3c585cc9371c)` handle)` {#interfaceRDPDFDocGState_1a8b4c2f6b12a264d4c0d0219d2bc14a5f}

create an Graphic State object.

this method is not supplied for developers, but invoked inner.

#### Parameters
* `doc` Document handle. 

* `handle` GState handle.

#### `public virtual bool `[`setStrokeAlpha:`](RDPDFDocGState.md#interfaceRDPDFDocGState_1a9bbef20bb6523a81e450120308a43312)`(int alpha)` {#interfaceRDPDFDocGState_1a9bbef20bb6523a81e450120308a43312}

set alpha value for stroke.

#### Parameters
* `alpha` alpha value in range [0, 255].

#### Returns
true or false.

#### `public virtual bool `[`setFillAlpha:`](RDPDFDocGState.md#interfaceRDPDFDocGState_1abd45cd29309c9794fbfd0d75d2393be9)`(int alpha)` {#interfaceRDPDFDocGState_1abd45cd29309c9794fbfd0d75d2393be9}

set alpha value for fill.

#### Parameters
* `alpha` alpha value in range [0, 255].

#### Returns
true or false.

#### `public virtual bool `[`setStrokeDash:dash:dash_cnt:`](RDPDFDocGState.md#interfaceRDPDFDocGState_1a12d4bb532adc12b0cb8d26c90d249372)`(const float *,int,float phase)` {#interfaceRDPDFDocGState_1a12d4bb532adc12b0cb8d26c90d249372}

set dash for stroke operation.

#### Parameters
* `dash` dash array, if null, means set to solid. 

* `dash_cnt` dash array length 

* `phase` phase value, mostly, it is 0. 

#### Returns
true or false. eaxmple: [2, 1], 0 means 2 on, 1 off, 2 on, 1 off, … [2, 1], 0.5 means 1.5 on, 1 off, 2 on 1 off, … for more details, plz see PDF-Reference 1.7 (4.3.2) Line Dash Pattern.

#### `public virtual bool `[`setBlendMode:`](RDPDFDocGState.md#interfaceRDPDFDocGState_1a38788b50e3dfb8386a313c2be52244e2)`(int bmode)` {#interfaceRDPDFDocGState_1a38788b50e3dfb8386a313c2be52244e2}

set blend mode to graphic state.

#### Parameters
* `bmode` 2:Multipy 3:Screen 4:Overlay 5:Darken 6:Lighten 7:ColorDodge 8:ColorBurn 9:Difference 10:Exclusion 11:Hue 12:Saturation 13:Color 14:Luminosity others:Normal 

#### Returns
true or false.

#### `protected `[`PDF_DOC_GSTATE`](#PDFIOS_8h_1a46099e332c61032dddcb3c585cc9371c)` `[`m_handle`](RDPDFDocGState.md#interfaceRDPDFDocGState_1ae411875b97b2a5f70dc3e02eab437b58) {#interfaceRDPDFDocGState_1ae411875b97b2a5f70dc3e02eab437b58}

#### `protected `[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)` `[`m_doc`](RDPDFDocGState.md#interfaceRDPDFDocGState_1a41045badfcb70bd86090cb4009927b6f) {#interfaceRDPDFDocGState_1a41045badfcb70bd86090cb4009927b6f}

