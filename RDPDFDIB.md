# class `RDPDFDIB` {#interfaceRDPDFDIB}

```
class RDPDFDIB
  : public NSObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`PDF_DIB`](#PDFIOS_8h_1aaf3dafdce11219890632a53f0c073158)` `[`handle`](RDPDFDIB.md#interfaceRDPDFDIB_1a20f33599dec5a43f105edde002aebefd) | 
`public virtual id `[`init:width:`](RDPDFDIB.md#interfaceRDPDFDIB_1aef7281d18b3eb5cc8b66b8561a8c17f3)`(int,int height)` | create a DIB object
`public virtual void `[`resize:newWidth:`](RDPDFDIB.md#interfaceRDPDFDIB_1a1ab02aa270a9ae2879e11354f7851262)`(int,int newHeight)` | resize a DIB object
`public virtual void * `[`data`](RDPDFDIB.md#interfaceRDPDFDIB_1a0f35f54d48ef1c4242baf928075d34b0)`()` | get pixels data.
`public virtual int `[`width`](RDPDFDIB.md#interfaceRDPDFDIB_1a6934e36d564962cfda897685fa32725f)`()` | get width.
`public virtual int `[`height`](RDPDFDIB.md#interfaceRDPDFDIB_1a7d80a1d4fe3a52c6f110c630a25dc94b)`()` | get height.
`public virtual void `[`erase:`](RDPDFDIB.md#interfaceRDPDFDIB_1a3dda4ead38972bb1e89639b5d5bc89d6)`(int color)` | 
`public virtual CGImageRef `[`image`](RDPDFDIB.md#interfaceRDPDFDIB_1a79808d81b11dedde5295f7836a02e010)`()` | 
`protected `[`PDF_DIB`](#PDFIOS_8h_1aaf3dafdce11219890632a53f0c073158)` `[`m_dib`](RDPDFDIB.md#interfaceRDPDFDIB_1ae09fb25f2785ece67dc5a3e7560f145b) | 

## Members

#### `{property} `[`PDF_DIB`](#PDFIOS_8h_1aaf3dafdce11219890632a53f0c073158)` `[`handle`](RDPDFDIB.md#interfaceRDPDFDIB_1a20f33599dec5a43f105edde002aebefd) {#interfaceRDPDFDIB_1a20f33599dec5a43f105edde002aebefd}

#### `public virtual id `[`init:width:`](RDPDFDIB.md#interfaceRDPDFDIB_1aef7281d18b3eb5cc8b66b8561a8c17f3)`(int,int height)` {#interfaceRDPDFDIB_1aef7281d18b3eb5cc8b66b8561a8c17f3}

create a DIB object

#### Parameters
* `width` width in pixels 

* `height` height in pixels

#### `public virtual void `[`resize:newWidth:`](RDPDFDIB.md#interfaceRDPDFDIB_1a1ab02aa270a9ae2879e11354f7851262)`(int,int newHeight)` {#interfaceRDPDFDIB_1a1ab02aa270a9ae2879e11354f7851262}

resize a DIB object

#### Parameters
* `newWidth` width in pixels 

* `newHeight` height in pixels

#### `public virtual void * `[`data`](RDPDFDIB.md#interfaceRDPDFDIB_1a0f35f54d48ef1c4242baf928075d34b0)`()` {#interfaceRDPDFDIB_1a0f35f54d48ef1c4242baf928075d34b0}

get pixels data.

#### `public virtual int `[`width`](RDPDFDIB.md#interfaceRDPDFDIB_1a6934e36d564962cfda897685fa32725f)`()` {#interfaceRDPDFDIB_1a6934e36d564962cfda897685fa32725f}

get width.

#### Returns
width in pixels

#### `public virtual int `[`height`](RDPDFDIB.md#interfaceRDPDFDIB_1a7d80a1d4fe3a52c6f110c630a25dc94b)`()` {#interfaceRDPDFDIB_1a7d80a1d4fe3a52c6f110c630a25dc94b}

get height.

#### Returns
height in pixels

#### `public virtual void `[`erase:`](RDPDFDIB.md#interfaceRDPDFDIB_1a3dda4ead38972bb1e89639b5d5bc89d6)`(int color)` {#interfaceRDPDFDIB_1a3dda4ead38972bb1e89639b5d5bc89d6}

#### `public virtual CGImageRef `[`image`](RDPDFDIB.md#interfaceRDPDFDIB_1a79808d81b11dedde5295f7836a02e010)`()` {#interfaceRDPDFDIB_1a79808d81b11dedde5295f7836a02e010}

#### `protected `[`PDF_DIB`](#PDFIOS_8h_1aaf3dafdce11219890632a53f0c073158)` `[`m_dib`](RDPDFDIB.md#interfaceRDPDFDIB_1ae09fb25f2785ece67dc5a3e7560f145b) {#interfaceRDPDFDIB_1ae09fb25f2785ece67dc5a3e7560f145b}

