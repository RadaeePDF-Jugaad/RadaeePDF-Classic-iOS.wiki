# class `RDPDFDocFont` {#interfaceRDPDFDocFont}

```
class RDPDFDocFont
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_DOC_FONT`](#PDFIOS_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` `[`handle`](RDPDFDocFont.md#interfaceRDPDFDocFont_1ab28e40f30de6bbbd2aeeb4f80890832e) | 
`public virtual id `[`init:doc:`](RDPDFDocFont.md#interfaceRDPDFDocFont_1ac972013f180a0fae35ec76b49dd587fc)`(`[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)`,`[`PDF_DOC_FONT`](#PDFIOS_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` handle)` | create an Font object.
`public virtual float `[`ascent`](RDPDFDocFont.md#interfaceRDPDFDocFont_1aa3b9af3e7851e5b73a1220b9dc188c3f)`()` | get font ascent
`public virtual float `[`descent`](RDPDFDocFont.md#interfaceRDPDFDocFont_1abd7c79a036a2ebdc974799c23f7c27c9)`()` | get font descent
`protected `[`PDF_DOC_FONT`](#PDFIOS_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` `[`m_handle`](RDPDFDocFont.md#interfaceRDPDFDocFont_1a0824e1344a4e8890834f9134d3154686) | 
`protected `[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)` `[`m_doc`](RDPDFDocFont.md#interfaceRDPDFDocFont_1a89cb29ab1a3cf1684b416ae50cc35b51) | 

## Members

#### `{property} `[`PDF_DOC_FONT`](#PDFIOS_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` `[`handle`](RDPDFDocFont.md#interfaceRDPDFDocFont_1ab28e40f30de6bbbd2aeeb4f80890832e) {#interfaceRDPDFDocFont_1ab28e40f30de6bbbd2aeeb4f80890832e}

#### `public virtual id `[`init:doc:`](RDPDFDocFont.md#interfaceRDPDFDocFont_1ac972013f180a0fae35ec76b49dd587fc)`(`[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)`,`[`PDF_DOC_FONT`](#PDFIOS_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` handle)` {#interfaceRDPDFDocFont_1ac972013f180a0fae35ec76b49dd587fc}

create an Font object.

this method is not supplied for developers, but invoked inner.

#### Parameters
* `doc` Document handle. 

* `handle` FONT handle.

#### `public virtual float `[`ascent`](RDPDFDocFont.md#interfaceRDPDFDocFont_1aa3b9af3e7851e5b73a1220b9dc188c3f)`()` {#interfaceRDPDFDocFont_1aa3b9af3e7851e5b73a1220b9dc188c3f}

get font ascent

#### Returns
ascent based in 1, for example: 0.88f

#### `public virtual float `[`descent`](RDPDFDocFont.md#interfaceRDPDFDocFont_1abd7c79a036a2ebdc974799c23f7c27c9)`()` {#interfaceRDPDFDocFont_1abd7c79a036a2ebdc974799c23f7c27c9}

get font descent

#### Returns
descent based in 1, for example: -0.12f

#### `protected `[`PDF_DOC_FONT`](#PDFIOS_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` `[`m_handle`](RDPDFDocFont.md#interfaceRDPDFDocFont_1a0824e1344a4e8890834f9134d3154686) {#interfaceRDPDFDocFont_1a0824e1344a4e8890834f9134d3154686}

#### `protected `[`PDF_DOC`](#PDFIOS_8h_1a954646029129458daa4f9e4f2de928f6)` `[`m_doc`](RDPDFDocFont.md#interfaceRDPDFDocFont_1a89cb29ab1a3cf1684b416ae50cc35b51) {#interfaceRDPDFDocFont_1a89cb29ab1a3cf1684b416ae50cc35b51}

