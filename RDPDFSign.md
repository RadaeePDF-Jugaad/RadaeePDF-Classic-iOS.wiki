# class `RDPDFSign` {#interfaceRDPDFSign}

```
class RDPDFSign
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_SIGN`](#PDFIOS_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` `[`handle`](RDPDFSign.md#interfaceRDPDFSign_1add29d68d043f62d76f933a8727367bd4) | 
`public virtual id `[`init:`](RDPDFSign.md#interfaceRDPDFSign_1a6762a1b1f12ba9d62a9623e24497dfde)`(`[`PDF_SIGN`](#PDFIOS_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` sign)` | 
`public virtual NSString * `[`issue`](RDPDFSign.md#interfaceRDPDFSign_1a59a3b7438ad066c2a68f5f6347101fdf)`()` | sign date time
`public virtual NSString * `[`subject`](RDPDFSign.md#interfaceRDPDFSign_1a7037dae1483f621b7a8f59fbb7d3a388)`()` | get sign subject
`public virtual long `[`version`](RDPDFSign.md#interfaceRDPDFSign_1aad97b3dce39a1fee015649ecf4d79fa7)`()` | get sign version
`public virtual NSString * `[`name`](RDPDFSign.md#interfaceRDPDFSign_1a8a07a52aecb7d4fedd5ead0599103e53)`()` | get signer name.
`public virtual NSString * `[`reason`](RDPDFSign.md#interfaceRDPDFSign_1a35c97c98a937dbbbeb1d8da0b14ea34d)`()` | get sign reason
`public virtual NSString * `[`location`](RDPDFSign.md#interfaceRDPDFSign_1a1b268c0069ab9ec5e9530269b5e7a1e6)`()` | get sign location.
`public virtual NSString * `[`contact`](RDPDFSign.md#interfaceRDPDFSign_1a4e8eb1d11d6aba1f1e3a2aa9d0e78b57)`()` | get sign contact string
`public virtual NSString * `[`modTime`](RDPDFSign.md#interfaceRDPDFSign_1a157f3e6d56854bdd96b62f60ef41e2a1)`()` | get sign date time
`protected `[`PDF_SIGN`](#PDFIOS_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` `[`m_sign`](RDPDFSign.md#interfaceRDPDFSign_1a9a8a9bbb372b656ca56fcb44a7832226) | 

## Members

#### `{property} `[`PDF_SIGN`](#PDFIOS_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` `[`handle`](RDPDFSign.md#interfaceRDPDFSign_1add29d68d043f62d76f933a8727367bd4) {#interfaceRDPDFSign_1add29d68d043f62d76f933a8727367bd4}

#### `public virtual id `[`init:`](RDPDFSign.md#interfaceRDPDFSign_1a6762a1b1f12ba9d62a9623e24497dfde)`(`[`PDF_SIGN`](#PDFIOS_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` sign)` {#interfaceRDPDFSign_1a6762a1b1f12ba9d62a9623e24497dfde}

#### `public virtual NSString * `[`issue`](RDPDFSign.md#interfaceRDPDFSign_1a59a3b7438ad066c2a68f5f6347101fdf)`()` {#interfaceRDPDFSign_1a59a3b7438ad066c2a68f5f6347101fdf}

sign date time

#### Returns
date time.

#### `public virtual NSString * `[`subject`](RDPDFSign.md#interfaceRDPDFSign_1a7037dae1483f621b7a8f59fbb7d3a388)`()` {#interfaceRDPDFSign_1a7037dae1483f621b7a8f59fbb7d3a388}

get sign subject

#### Returns
sign subject

#### `public virtual long `[`version`](RDPDFSign.md#interfaceRDPDFSign_1aad97b3dce39a1fee015649ecf4d79fa7)`()` {#interfaceRDPDFSign_1aad97b3dce39a1fee015649ecf4d79fa7}

get sign version

#### Returns
sign version

#### `public virtual NSString * `[`name`](RDPDFSign.md#interfaceRDPDFSign_1a8a07a52aecb7d4fedd5ead0599103e53)`()` {#interfaceRDPDFSign_1a8a07a52aecb7d4fedd5ead0599103e53}

get signer name.

#### Returns
name string.

#### `public virtual NSString * `[`reason`](RDPDFSign.md#interfaceRDPDFSign_1a35c97c98a937dbbbeb1d8da0b14ea34d)`()` {#interfaceRDPDFSign_1a35c97c98a937dbbbeb1d8da0b14ea34d}

get sign reason

#### Returns
reason string

#### `public virtual NSString * `[`location`](RDPDFSign.md#interfaceRDPDFSign_1a1b268c0069ab9ec5e9530269b5e7a1e6)`()` {#interfaceRDPDFSign_1a1b268c0069ab9ec5e9530269b5e7a1e6}

get sign location.

#### Returns
location description.

#### `public virtual NSString * `[`contact`](RDPDFSign.md#interfaceRDPDFSign_1a4e8eb1d11d6aba1f1e3a2aa9d0e78b57)`()` {#interfaceRDPDFSign_1a4e8eb1d11d6aba1f1e3a2aa9d0e78b57}

get sign contact string

#### Returns
contact address or phone.

#### `public virtual NSString * `[`modTime`](RDPDFSign.md#interfaceRDPDFSign_1a157f3e6d56854bdd96b62f60ef41e2a1)`()` {#interfaceRDPDFSign_1a157f3e6d56854bdd96b62f60ef41e2a1}

get sign date time

#### Returns
date time.

#### `protected `[`PDF_SIGN`](#PDFIOS_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` `[`m_sign`](RDPDFSign.md#interfaceRDPDFSign_1a9a8a9bbb372b656ca56fcb44a7832226) {#interfaceRDPDFSign_1a9a8a9bbb372b656ca56fcb44a7832226}

