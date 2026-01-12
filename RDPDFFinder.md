# class `RDPDFFinder` {#interfaceRDPDFFinder}

```
class RDPDFFinder
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual id `[`init:`](RDPDFFinder.md#interfaceRDPDFFinder_1a5948e3c3e3c5175895f9dfebb7ad3af8)`(`[`PDF_FINDER`](#PDFIOS_8h_1ab49459772f8513b601a0fe2cdc4786cf)` handle)` | create an finder object.
`public virtual int `[`count`](RDPDFFinder.md#interfaceRDPDFFinder_1a185867290cd0136386a7f3b7f097df63)`()` | get found count.
`public virtual int `[`objsIndex:`](RDPDFFinder.md#interfaceRDPDFFinder_1aa7919575d937ae96655b81f59a088041)`(int find_index)` | get char index in page, by find index.
`public virtual int `[`objsEnd:`](RDPDFFinder.md#interfaceRDPDFFinder_1a3576591e901494e2b132cbb0f6945cf6)`(int find_index)` | get char end index in page, by find index.
`protected `[`PDF_FINDER`](#PDFIOS_8h_1ab49459772f8513b601a0fe2cdc4786cf)` `[`m_handle`](RDPDFFinder.md#interfaceRDPDFFinder_1a617a948cee75d4bc38fd926a378bbc05) | 

## Members

#### `public virtual id `[`init:`](RDPDFFinder.md#interfaceRDPDFFinder_1a5948e3c3e3c5175895f9dfebb7ad3af8)`(`[`PDF_FINDER`](#PDFIOS_8h_1ab49459772f8513b601a0fe2cdc4786cf)` handle)` {#interfaceRDPDFFinder_1a5948e3c3e3c5175895f9dfebb7ad3af8}

create an finder object.

this method is not supplied for developers, but invoked inner.

#### Parameters
* `handle` FINDER handle.

#### `public virtual int `[`count`](RDPDFFinder.md#interfaceRDPDFFinder_1a185867290cd0136386a7f3b7f097df63)`()` {#interfaceRDPDFFinder_1a185867290cd0136386a7f3b7f097df63}

get found count.

#### Returns
how many times found for special key string.

#### `public virtual int `[`objsIndex:`](RDPDFFinder.md#interfaceRDPDFFinder_1aa7919575d937ae96655b81f59a088041)`(int find_index)` {#interfaceRDPDFFinder_1aa7919575d937ae96655b81f59a088041}

get char index in page, by find index.

to invoke this function, developers should call Page_objsStart before. 
#### Parameters
* `find_index` find index, range: [0, [count](RDPDFFinder.md#interfaceRDPDFFinder_1a185867290cd0136386a7f3b7f097df63) - 1]. 

#### Returns
char index in page, range: [0, [objsCount (RDPDFPage)](RDPDFPage.md#interfaceRDPDFPage_1a422bb3db7e4e35dc1bdf933890f568b7) - 1].

#### `public virtual int `[`objsEnd:`](RDPDFFinder.md#interfaceRDPDFFinder_1a3576591e901494e2b132cbb0f6945cf6)`(int find_index)` {#interfaceRDPDFFinder_1a3576591e901494e2b132cbb0f6945cf6}

get char end index in page, by find index.

to invoke this function, developers should call Page_objsStart before. 
#### Parameters
* `finder` returned from Page_findOpen 

* `index` find index, range: [0, RDPDFFinder.coun() - 1]. 

#### Returns
char index in page, range: [0, [objsCount (RDPDFPage)](RDPDFPage.md#interfaceRDPDFPage_1a422bb3db7e4e35dc1bdf933890f568b7) - 1].

#### `protected `[`PDF_FINDER`](#PDFIOS_8h_1ab49459772f8513b601a0fe2cdc4786cf)` `[`m_handle`](RDPDFFinder.md#interfaceRDPDFFinder_1a617a948cee75d4bc38fd926a378bbc05) {#interfaceRDPDFFinder_1a617a948cee75d4bc38fd926a378bbc05}

