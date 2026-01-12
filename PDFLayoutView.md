# class `PDFLayoutView` {#interfacePDFLayoutView}

```
class PDFLayoutView
  : public UIScrollView
  : public <UIScrollViewDelegate>
  : public <PDFOffScreenDelegate>
  : public <RDVLayoutDelegate>
  : public <PDFJSDelegate>
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} NSUInteger `[`singleViewPageNo`](PDFLayoutView.md#interfacePDFLayoutView_1a8c85ad17562d5482d182a315ce532033) | 
`public virtual id `[`initWithFrame:`](PDFLayoutView.md#interfacePDFLayoutView_1ab832cf4bae0bc31d5495f8c71cd26c34)`(CGRect frame)` | 
`public virtual id `[`initWithCoder:`](PDFLayoutView.md#interfacePDFLayoutView_1a7ce6ab9d4af02c0bb10cadcbf1cf9366)`(NSCoder * aDecoder)` | 
`public virtual BOOL `[`PDFOpen:doc:page_gap:canvas:`](PDFLayoutView.md#interfacePDFLayoutView_1a5bcd7d1e173593fcb8da437cd1884195)`(`[`RDPDFDoc`](RDPDFDoc.md)` *,int,`[`RDPDFCanvas`](RDPDFCanvas.md)` *,id< `[`PDFLayoutDelegate`](#protocolPDFLayoutDelegate-p)` > del)` | 
`public virtual void `[`PDFClose`](PDFLayoutView.md#interfacePDFLayoutView_1afa98fd183e8c8ec203903329e8f0e22d)`()` | 
`public virtual int `[`PDFGetVMode`](PDFLayoutView.md#interfacePDFLayoutView_1a633a8908cb5f7d4c05fb49242bbce81f)`()` | 
`public virtual void `[`PDFSetVMode:`](PDFLayoutView.md#interfacePDFLayoutView_1afd52056cb0e6785b902a30808453f240)`(int vmode)` | 
`public virtual void `[`PDFSaveView`](PDFLayoutView.md#interfacePDFLayoutView_1a74aa267350b1fd32defe1ba11aa8eba4)`()` | 
`public virtual void `[`PDFRestoreView`](PDFLayoutView.md#interfacePDFLayoutView_1a27d5765be20a21a993311d4747b56ae0)`()` | 
`public virtual bool `[`vFindStart:pat:match_case:`](PDFLayoutView.md#interfacePDFLayoutView_1a18f2b74b73d3d315bf4e23912ac5a132)`(NSString *,bool,bool whole_word)` | 
`public virtual void `[`vFind:`](PDFLayoutView.md#interfacePDFLayoutView_1a633caf5ba783e4601425fd2fc7d27739)`(int dir)` | 
`public virtual void `[`vFindEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a4c87ae4f31d9a23eaadb0981b1231bab)`()` | 
`public virtual void `[`vSelStart`](PDFLayoutView.md#interfacePDFLayoutView_1ac95f39e26f31108bdf68a78bab4c6760)`()` | 
`public virtual NSString * `[`vSelGetText`](PDFLayoutView.md#interfacePDFLayoutView_1ad2128085e9d7ed894a5cd718d35b592a)`()` | 
`public virtual BOOL `[`vSelMarkup:`](PDFLayoutView.md#interfacePDFLayoutView_1aeea079cb82e7dc176531c4630ea068a7)`(int type)` | 
`public virtual void `[`vSelEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a7e481ca6a79b4aa1c82026fe46867d3a)`()` | 
`public virtual bool `[`vNoteStart`](PDFLayoutView.md#interfacePDFLayoutView_1a1d498ef4a5402827bc5b3c273acdc41e)`()` | 
`public virtual void `[`vNoteEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a14f3efe69148891a6dbfedb2a06095f4)`()` | 
`public virtual void `[`vNoteCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a0ec789cfbf923227f63a54df0631c0ac)`()` | 
`public virtual bool `[`vInkStart`](PDFLayoutView.md#interfacePDFLayoutView_1acf86abbbcf26cc0dba2a1860c41c2b32)`()` | 
`public virtual void `[`vInkCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a8ffff42906c033bab862d7328df9b26a)`()` | 
`public virtual void `[`vInkEnd`](PDFLayoutView.md#interfacePDFLayoutView_1ab25f06ce15a86d4ec598c57b84260105)`()` | 
`public virtual bool `[`vPolygonStart`](PDFLayoutView.md#interfacePDFLayoutView_1a1f680d836661d0fa91f1996cdb9d915a)`()` | 
`public virtual void `[`vPolygonCancel`](PDFLayoutView.md#interfacePDFLayoutView_1acdbb6aaf9609ebca045164c8f37dd24e)`()` | 
`public virtual void `[`vPolygonEnd`](PDFLayoutView.md#interfacePDFLayoutView_1ab94ce36e95f95cbdc8b51c75f6ea7e55)`()` | 
`public virtual bool `[`vPolylineStart`](PDFLayoutView.md#interfacePDFLayoutView_1ac6a722cc9097c43f9b094e574696ca5c)`()` | 
`public virtual void `[`vPolylineCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a0584b7222f1e6b9051cbd39fb9aa5c34)`()` | 
`public virtual void `[`vPolylineEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a73a208c2ec160db28e52e3ba113cfab0)`()` | 
`public virtual bool `[`vLineStart`](PDFLayoutView.md#interfacePDFLayoutView_1a4fa03e8abc38c426470d30709aacd525)`()` | 
`public virtual void `[`vLineCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a3665b0a31477262c42e879444a6b7554)`()` | 
`public virtual void `[`vLineEnd`](PDFLayoutView.md#interfacePDFLayoutView_1ab19d10618d175ae192475ec074932464)`()` | 
`public virtual bool `[`vRectStart`](PDFLayoutView.md#interfacePDFLayoutView_1a3fe2a26f9fa9fafd62716bcedda4d8e1)`()` | 
`public virtual void `[`vRectCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a43c8190c9c52dcaaa517cddd3b3b10f8)`()` | 
`public virtual void `[`vRectEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a277c8f6b14942f43e1aa3598ced84c7d)`()` | 
`public virtual bool `[`vEllipseStart`](PDFLayoutView.md#interfacePDFLayoutView_1ac0c3453f7284308ed2fc7f130e8cfbdd)`()` | 
`public virtual void `[`vEllipseCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a087f48bd67671f84e61c65be05b2bc7b)`()` | 
`public virtual void `[`vEllipseEnd`](PDFLayoutView.md#interfacePDFLayoutView_1ab07b9c0105dd8496d8fe5be7a90a17ed)`()` | 
`public virtual BOOL `[`vImageStart`](PDFLayoutView.md#interfacePDFLayoutView_1aef2b5466683fa1b5159ab508fa323735)`()` | 
`public virtual void `[`vImageCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a943b276772d856ee8363222e81a69ed9)`()` | 
`public virtual void `[`vImageEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a0c1436527f4378af2355111f3e974057)`()` | 
`public virtual BOOL `[`useTempImage`](PDFLayoutView.md#interfacePDFLayoutView_1a132a8a318bbd3c87944f490b3a43aeca)`()` | 
`public virtual bool `[`vEditboxStart`](PDFLayoutView.md#interfacePDFLayoutView_1a29fe9c1363860389160aba7ad4234812)`()` | 
`public virtual void `[`vEditboxCancel`](PDFLayoutView.md#interfacePDFLayoutView_1aa22e18e75b2bab2f5852b0c94eb88dd3)`()` | 
`public virtual void `[`vEditboxEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a2cfe6f5f13767a6d66f7198f442d77d9)`()` | 
`public virtual void `[`vAnnotPerform`](PDFLayoutView.md#interfacePDFLayoutView_1a2a6c956f07d86e3940dd04145618f60d)`()` | 
`public virtual void `[`vAnnotRemove`](PDFLayoutView.md#interfacePDFLayoutView_1a2e59c97e1610b0dec34e7d4f7b3df6ce)`()` | 
`public virtual void `[`vAnnotEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a7da2a833cf1d5cb229623dea4768f5f5)`()` | 
`public virtual `[`RDPDFAnnot`](RDPDFAnnot.md)` * `[`vGetTextAnnot:x:`](PDFLayoutView.md#interfacePDFLayoutView_1aa1ca8ae8cb15412118f846452ab58b02)`(int,int y)` | 
`public virtual void `[`vAddTextAnnot:x:y:text:`](PDFLayoutView.md#interfacePDFLayoutView_1a2da6a997230a45ef494c1151b4b993fd)`(int,int,NSString *,NSString * subject)` | 
`public virtual void `[`vGetPos:`](PDFLayoutView.md#interfacePDFLayoutView_1a0249d4f1a055bf9dc9c93c4328cd3037)`(RDVPos * pos)` | 
`public virtual void `[`vGetPos:x:y:`](PDFLayoutView.md#interfacePDFLayoutView_1ab743284982ca68495cffae297f019f62)`(RDVPos * pos,int x,int y)` | 
`public virtual void `[`vGoto:`](PDFLayoutView.md#interfacePDFLayoutView_1af4e285c431005411275ee7b4f3b88f1f)`(int pageno)` | 
`public virtual void `[`vUndo`](PDFLayoutView.md#interfacePDFLayoutView_1a72119d52688744a959616fdfa5d995d5)`()` | 
`public virtual void `[`vRedo`](PDFLayoutView.md#interfacePDFLayoutView_1a7d8dbe7d26579129bbea9e2efba0dfcc)`()` | 
`public virtual void `[`vClearOP`](PDFLayoutView.md#interfacePDFLayoutView_1a01b9693f91041a1bd72e5133283ab0df)`()` | 
`public virtual void `[`PDFSetGBColor:`](PDFLayoutView.md#interfacePDFLayoutView_1a0fbe22592cb0f2ca65e1451ac630d652)`(int color)` | 
`public virtual void `[`setDoubleTapZoomMode:`](PDFLayoutView.md#interfacePDFLayoutView_1adb9f24cd924d8af190cb3399ab0127bd)`(int mode)` | 
`public virtual void `[`vUpdateAnnotPage`](PDFLayoutView.md#interfacePDFLayoutView_1ac05bf1a520af0da700baf818ee971dbe)`()` | 
`public virtual void `[`vUpdatePage:`](PDFLayoutView.md#interfacePDFLayoutView_1a9ce679949ac82681730e4e5945e3a020)`(int pageno)` | 
`public virtual void `[`vUpdateRange`](PDFLayoutView.md#interfacePDFLayoutView_1abc371152b2307acb49c786c1e4173d03)`()` | 
`public virtual CGFloat `[`vGetPixSize`](PDFLayoutView.md#interfacePDFLayoutView_1a6068219e58833d83ec4e49191f251412)`()` | 
`public virtual BOOL `[`isModified`](PDFLayoutView.md#interfacePDFLayoutView_1a44b37669eff11a045ca974289af3b389)`()` | 
`public virtual void `[`setModified:force:`](PDFLayoutView.md#interfacePDFLayoutView_1ada9693008b00d5bf3a7bda83434bdca1)`(BOOL modified,BOOL force)` | 
`public virtual BOOL `[`PDFSignField:vp:`](PDFLayoutView.md#interfacePDFLayoutView_1ae3bc14c5166bed20d5bbe302143ea4fd)`(RDVPage *,`[`RDPDFAnnot`](RDPDFAnnot.md)` * annot)` | 
`public virtual BOOL `[`saveImageFromAnnotAtIndex:atPage:savePath:size:`](PDFLayoutView.md#interfacePDFLayoutView_1ae6064ac5e445b933c72bd137a4791378)`(int index,int pageno,NSString * path,CGSize size)` | 
`public virtual NSString * `[`getImageFromAnnot:`](PDFLayoutView.md#interfacePDFLayoutView_1aea96cdbfa2f7085fdad0df3bdba20493)`(`[`RDPDFAnnot`](RDPDFAnnot.md)` * annot)` | 
`public virtual NSString * `[`emptyImageFromAnnot:`](PDFLayoutView.md#interfacePDFLayoutView_1a6dbb7553a43325208d4ba8a248b6915b)`(`[`RDPDFAnnot`](RDPDFAnnot.md)` * annot)` | 
`public virtual NSString * `[`emptyAnnotWithSize:`](PDFLayoutView.md#interfacePDFLayoutView_1ab57fdbc747a391337e84887f420c3176)`(CGSize size)` | 
`public virtual BOOL `[`addAttachmentFromPath:`](PDFLayoutView.md#interfacePDFLayoutView_1aa07d9a757059e5e49047ff6e9733a507)`(NSString * path)` | 
`public virtual BOOL `[`canSaveDocument`](PDFLayoutView.md#interfacePDFLayoutView_1a1442ae273b5e5a94e54247105b565f16)`()` | 
`public virtual void `[`setReadOnly:`](PDFLayoutView.md#interfacePDFLayoutView_1ad2e616c4516ca3543ae3d17df3b634d9)`(BOOL enabled)` | 
`public virtual `[`PDF_RECT`](PDF_RECT.md)` `[`pdfRectFromScreenRect:`](PDFLayoutView.md#interfacePDFLayoutView_1a7009d7ea5893e5ec577849e55bef4a8d)`(CGRect screenRect)` | 
`public virtual CGPoint `[`screenPointsFromPdfPoints:x:y:`](PDFLayoutView.md#interfacePDFLayoutView_1ad793d7c0c5ef659edc7e86dc3d446c4b)`(float,float,int pageNum)` | 
`public virtual CGRect `[`screenRectFromPdfRect:left:top:right:bottom:`](PDFLayoutView.md#interfacePDFLayoutView_1af2778049c67472269c6793b4bd8a34ba)`(float,float,float,float,int pageNum)` | 
`public virtual RDVFinder * `[`getView`](PDFLayoutView.md#interfacePDFLayoutView_1af372d16ae5e9afaa472a6a2d51eb0a17)`()` | 
`protected `[`RDPDFDoc`](RDPDFDoc.md)` * `[`m_doc`](PDFLayoutView.md#interfacePDFLayoutView_1a2c0b889b802d13398d6ff72d295cc2e6) | 
`protected RDVLayout * `[`m_layout`](PDFLayoutView.md#interfacePDFLayoutView_1a6879646a0d44f04b8f8f65eaf680e616) | 
`protected NSTimer * `[`m_timer`](PDFLayoutView.md#interfacePDFLayoutView_1a155c41b75c17067dc75a00e01fea856a) | 
`protected enum `[`LAYOUT_STATUS`](PDFLayoutView.md#interfacePDFLayoutView_1a3e2f67a5acf3528eca60fd18ece4d6f1)` `[`m_status`](PDFLayoutView.md#interfacePDFLayoutView_1a83d75ef140777b722882ae3ff3b6d560) | 
`protected float `[`m_scale_pix`](PDFLayoutView.md#interfacePDFLayoutView_1a6f5ffa23cfa68ede44fea0a3c0ecc813) | 
`protected float `[`m_zoom`](PDFLayoutView.md#interfacePDFLayoutView_1ac623f74e04092e573d6ae4661fc8131a) | 
`protected RDVPos `[`m_zoom_pos`](PDFLayoutView.md#interfacePDFLayoutView_1a6d4f5679c3bf965d4245a70f8cadd4bb) | 
`protected CGPoint `[`zoomPoint`](PDFLayoutView.md#interfacePDFLayoutView_1a31381d230527022659aa8545725240d8) | 
`protected UIView * `[`m_child`](PDFLayoutView.md#interfacePDFLayoutView_1ac26a5827fabf0677e9b30340e6c454d5) | 
`protected `[`RDPDFCanvas`](RDPDFCanvas.md)` * `[`m_canvas`](PDFLayoutView.md#interfacePDFLayoutView_1a08dae6f0f5ecf1777b9054dc1c045a27) | 
`protected id< `[`PDFLayoutDelegate`](#protocolPDFLayoutDelegate-p)` > `[`m_del`](PDFLayoutView.md#interfacePDFLayoutView_1a83fc0e0841ced429e7401f8f55ad585b) | 
`protected bool `[`m_modified`](PDFLayoutView.md#interfacePDFLayoutView_1ab0fce4dadf1f481ffdaa0fde31377648) | 
`protected NSTimeInterval `[`m_tstamp`](PDFLayoutView.md#interfacePDFLayoutView_1ac59a363ff7b99ee2454e92c1263bdde9) | 
`protected NSTimeInterval `[`m_tstamp_tap`](PDFLayoutView.md#interfacePDFLayoutView_1ab69f2ab6dcd2accb0c048752f0d28aad) | 
`protected float `[`m_tx`](PDFLayoutView.md#interfacePDFLayoutView_1aa529b6e211885d8cb35922fd7a7e278e) | 
`protected float `[`m_ty`](PDFLayoutView.md#interfacePDFLayoutView_1a5d5f696f8a52ba8bebc4018276499145) | 
`protected float `[`m_px`](PDFLayoutView.md#interfacePDFLayoutView_1a9f295b691bf5bf86287f3ffb4408f3a7) | 
`protected float `[`m_py`](PDFLayoutView.md#interfacePDFLayoutView_1a8a5883d04adff5bb75c05880d142c56a) | 
`protected int `[`m_page_gap`](PDFLayoutView.md#interfacePDFLayoutView_1a2e6fa6d44645040de22b20b7e3b4af01) | 
`protected int `[`m_w`](PDFLayoutView.md#interfacePDFLayoutView_1ad57feb9f8fdb6b4372efeac8b8f39b55) | 
`protected int `[`m_h`](PDFLayoutView.md#interfacePDFLayoutView_1ababc86cd799c93a57d83277a575fe13c) | 
`protected int `[`m_cur_page`](PDFLayoutView.md#interfacePDFLayoutView_1a10c42f038e7f06229c2898c0f057c051) | 
`protected RDVSel * `[`m_sel`](PDFLayoutView.md#interfacePDFLayoutView_1a54862b62bb724cebb9540c28d0318fbf) | 
`protected RDVPos `[`m_sel_pos`](PDFLayoutView.md#interfacePDFLayoutView_1a9c7d9c79b39fc55ef99ecb942c1eecd7) | 
`protected `[`RDPDFInk`](RDPDFInk.md)` * `[`m_ink`](PDFLayoutView.md#interfacePDFLayoutView_1a058ddd6622898f1e255c00ad18ab3e10) | 
`protected `[`RDPDFPath`](RDPDFPath.md)` * `[`m_polygon`](PDFLayoutView.md#interfacePDFLayoutView_1adc215d07f2c643b2d80b366ecc717d51) | 
`protected int `[`m_annot_idx`](PDFLayoutView.md#interfacePDFLayoutView_1a123740c4f5e6578cbd5f0475e2ca22cb) | 
`protected `[`RDPDFAnnot`](RDPDFAnnot.md)` * `[`m_annot`](PDFLayoutView.md#interfacePDFLayoutView_1aace0edb9ea0c1cf0d563cf1ad7240659) | 
`protected RDVPos `[`m_annot_pos`](PDFLayoutView.md#interfacePDFLayoutView_1ad4da06632e546987dc8e885ecaf21125) | 
`protected `[`PDF_RECT`](PDF_RECT.md)` `[`m_annot_rect`](PDFLayoutView.md#interfacePDFLayoutView_1afa8b6ec315617177e438aaa890bba60a) | 
`protected int `[`m_note_cur`](PDFLayoutView.md#interfacePDFLayoutView_1a9047378b3fdfd209e1280bf2c9495d35) | 
`protected `[`PDF_POINT`](PDF_POINT.md)` * `[`m_lines`](PDFLayoutView.md#interfacePDFLayoutView_1a3eb525c851afa8977574ea20ae27c8ff) | 
`protected int `[`m_lines_cnt`](PDFLayoutView.md#interfacePDFLayoutView_1ab14d048204f27dce042596dce47d7e24) | 
`protected int `[`m_lines_max`](PDFLayoutView.md#interfacePDFLayoutView_1aee4e9ccaa2d2c04d85952821b0c7c3b9) | 
`protected bool `[`m_lines_drawing`](PDFLayoutView.md#interfacePDFLayoutView_1af804640aeccc276690eeea34601c0845) | 
`protected `[`PDF_POINT`](PDF_POINT.md)` * `[`m_rects`](PDFLayoutView.md#interfacePDFLayoutView_1aa229a0275b3b3597544fb91a95a79abc) | 
`protected int `[`m_rects_cnt`](PDFLayoutView.md#interfacePDFLayoutView_1aa1f5bfe284de140b448f163a8ecee56b) | 
`protected int `[`m_rects_max`](PDFLayoutView.md#interfacePDFLayoutView_1acbec13c834dbdb9a0751b9c99505ca24) | 
`protected bool `[`m_rects_drawing`](PDFLayoutView.md#interfacePDFLayoutView_1a9621118a291040b2d606592c95d2be42) | 
`protected `[`PDF_POINT`](PDF_POINT.md)` * `[`m_ellipse`](PDFLayoutView.md#interfacePDFLayoutView_1aba02feb8801ca4b39e2bb07425f06f2c) | 
`protected int `[`m_ellipse_cnt`](PDFLayoutView.md#interfacePDFLayoutView_1ab0c1adb1054820fa429e2f9013f11cd0) | 
`protected int `[`m_ellipse_max`](PDFLayoutView.md#interfacePDFLayoutView_1ae163bb046cb33eab5c9aafaa7adeabab) | 
`protected bool `[`m_ellipse_drawing`](PDFLayoutView.md#interfacePDFLayoutView_1a2a4f4bbf177753c3ccbc151db8140d30) | 
`protected BOOL `[`readOnlyEnabled`](PDFLayoutView.md#interfacePDFLayoutView_1a9a9adc644fffcc42e47ac804e14cf1eb) | 
`protected UIImage * `[`m_aimg`](PDFLayoutView.md#interfacePDFLayoutView_1ac34717306cc61808804cbacce480102d) | 
`protected `[`RDPDFDocImage`](RDPDFDocImage.md)` * `[`m_dimg`](PDFLayoutView.md#interfacePDFLayoutView_1a48d32747030c9e4aede5abcae5627dab) | 
`protected BOOL `[`isResizing`](PDFLayoutView.md#interfacePDFLayoutView_1a92776549a3b4b1c0695eeac86e0857e0) | 
`protected BOOL `[`isRotating`](PDFLayoutView.md#interfacePDFLayoutView_1ac271ddcccbf6038d1bb7c0ee22f1581c) | 
`protected BOOL `[`isDecelerating`](PDFLayoutView.md#interfacePDFLayoutView_1afad55d8c53cdcefdd39d71210d9719d9) | 
`protected BOOL `[`isAnimating`](PDFLayoutView.md#interfacePDFLayoutView_1ad9b12da3b209950e56f3e6c3df646f6a) | 
`protected BOOL `[`singlePage`](PDFLayoutView.md#interfacePDFLayoutView_1a3f7681500ade5c02a246713b99de9171) | 
`protected BOOL `[`doublePage`](PDFLayoutView.md#interfacePDFLayoutView_1a84f1c821c15b7044ae60c71631e493c0) | 
`protected BOOL `[`firstPageSingle`](PDFLayoutView.md#interfacePDFLayoutView_1a3049552c653018d02aa46859b13fc0e5) | 
`protected CGPoint `[`touchBeginPoint`](PDFLayoutView.md#interfacePDFLayoutView_1acb2cfc0e152064542d20329b427ae496) | 
`protected CGPoint `[`touchPoint`](PDFLayoutView.md#interfacePDFLayoutView_1aba178d4cc82fcc750fe399a27c444c97) | 
`protected CGPoint `[`touchEndPoint`](PDFLayoutView.md#interfacePDFLayoutView_1acebcbd0b76d5fb5a4b3743afa668e8a4) | 
`protected CGPoint `[`animatePoint`](PDFLayoutView.md#interfacePDFLayoutView_1a60e329f6bdb3fa9a5a73b4a3b5f1b1fe) | 
`protected NSTimeInterval `[`m_doubleTapTime`](PDFLayoutView.md#interfacePDFLayoutView_1a1e04814b5cffd53ca21e462ff140c5b8) | 
`protected int `[`m_doubleTapCount`](PDFLayoutView.md#interfacePDFLayoutView_1a70164b4734b1851fb2098e9fd224093f) | 
`protected NSDate * `[`touchBeginTime`](PDFLayoutView.md#interfacePDFLayoutView_1a6ddb5322cb537daf32e387f63e671480) | 
`protected NSDate * `[`touchEndTime`](PDFLayoutView.md#interfacePDFLayoutView_1a5f7c8a4d2466699612e43ba25e0d77b6) | 
`protected int `[`begin_touch_page`](PDFLayoutView.md#interfacePDFLayoutView_1a8bec4d10a9b994ab1709ed65d789def0) | 
`protected int `[`doubleTapZoomMode`](PDFLayoutView.md#interfacePDFLayoutView_1a424f31acab89504bd11b6fa324e6bff4) | 
`protected int `[`readerBackgroundColor`](PDFLayoutView.md#interfacePDFLayoutView_1a296dc9c3af9a68020488d78992bd73e0) | 
`protected `[`RDPDFPage`](RDPDFPage.md)` * `[`tappedPage`](PDFLayoutView.md#interfacePDFLayoutView_1a214b9a1c4176bb2dfbdd0e0f0ccf909a) | 

## Members

#### `{property} NSUInteger `[`singleViewPageNo`](PDFLayoutView.md#interfacePDFLayoutView_1a8c85ad17562d5482d182a315ce532033) {#interfacePDFLayoutView_1a8c85ad17562d5482d182a315ce532033}

#### `public virtual id `[`initWithFrame:`](PDFLayoutView.md#interfacePDFLayoutView_1ab832cf4bae0bc31d5495f8c71cd26c34)`(CGRect frame)` {#interfacePDFLayoutView_1ab832cf4bae0bc31d5495f8c71cd26c34}

#### `public virtual id `[`initWithCoder:`](PDFLayoutView.md#interfacePDFLayoutView_1a7ce6ab9d4af02c0bb10cadcbf1cf9366)`(NSCoder * aDecoder)` {#interfacePDFLayoutView_1a7ce6ab9d4af02c0bb10cadcbf1cf9366}

#### `public virtual BOOL `[`PDFOpen:doc:page_gap:canvas:`](PDFLayoutView.md#interfacePDFLayoutView_1a5bcd7d1e173593fcb8da437cd1884195)`(`[`RDPDFDoc`](RDPDFDoc.md)` *,int,`[`RDPDFCanvas`](RDPDFCanvas.md)` *,id< `[`PDFLayoutDelegate`](#protocolPDFLayoutDelegate-p)` > del)` {#interfacePDFLayoutView_1a5bcd7d1e173593fcb8da437cd1884195}

#### `public virtual void `[`PDFClose`](PDFLayoutView.md#interfacePDFLayoutView_1afa98fd183e8c8ec203903329e8f0e22d)`()` {#interfacePDFLayoutView_1afa98fd183e8c8ec203903329e8f0e22d}

#### `public virtual int `[`PDFGetVMode`](PDFLayoutView.md#interfacePDFLayoutView_1a633a8908cb5f7d4c05fb49242bbce81f)`()` {#interfacePDFLayoutView_1a633a8908cb5f7d4c05fb49242bbce81f}

#### `public virtual void `[`PDFSetVMode:`](PDFLayoutView.md#interfacePDFLayoutView_1afd52056cb0e6785b902a30808453f240)`(int vmode)` {#interfacePDFLayoutView_1afd52056cb0e6785b902a30808453f240}

#### `public virtual void `[`PDFSaveView`](PDFLayoutView.md#interfacePDFLayoutView_1a74aa267350b1fd32defe1ba11aa8eba4)`()` {#interfacePDFLayoutView_1a74aa267350b1fd32defe1ba11aa8eba4}

#### `public virtual void `[`PDFRestoreView`](PDFLayoutView.md#interfacePDFLayoutView_1a27d5765be20a21a993311d4747b56ae0)`()` {#interfacePDFLayoutView_1a27d5765be20a21a993311d4747b56ae0}

#### `public virtual bool `[`vFindStart:pat:match_case:`](PDFLayoutView.md#interfacePDFLayoutView_1a18f2b74b73d3d315bf4e23912ac5a132)`(NSString *,bool,bool whole_word)` {#interfacePDFLayoutView_1a18f2b74b73d3d315bf4e23912ac5a132}

#### `public virtual void `[`vFind:`](PDFLayoutView.md#interfacePDFLayoutView_1a633caf5ba783e4601425fd2fc7d27739)`(int dir)` {#interfacePDFLayoutView_1a633caf5ba783e4601425fd2fc7d27739}

#### `public virtual void `[`vFindEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a4c87ae4f31d9a23eaadb0981b1231bab)`()` {#interfacePDFLayoutView_1a4c87ae4f31d9a23eaadb0981b1231bab}

#### `public virtual void `[`vSelStart`](PDFLayoutView.md#interfacePDFLayoutView_1ac95f39e26f31108bdf68a78bab4c6760)`()` {#interfacePDFLayoutView_1ac95f39e26f31108bdf68a78bab4c6760}

#### `public virtual NSString * `[`vSelGetText`](PDFLayoutView.md#interfacePDFLayoutView_1ad2128085e9d7ed894a5cd718d35b592a)`()` {#interfacePDFLayoutView_1ad2128085e9d7ed894a5cd718d35b592a}

#### `public virtual BOOL `[`vSelMarkup:`](PDFLayoutView.md#interfacePDFLayoutView_1aeea079cb82e7dc176531c4630ea068a7)`(int type)` {#interfacePDFLayoutView_1aeea079cb82e7dc176531c4630ea068a7}

#### `public virtual void `[`vSelEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a7e481ca6a79b4aa1c82026fe46867d3a)`()` {#interfacePDFLayoutView_1a7e481ca6a79b4aa1c82026fe46867d3a}

#### `public virtual bool `[`vNoteStart`](PDFLayoutView.md#interfacePDFLayoutView_1a1d498ef4a5402827bc5b3c273acdc41e)`()` {#interfacePDFLayoutView_1a1d498ef4a5402827bc5b3c273acdc41e}

#### `public virtual void `[`vNoteEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a14f3efe69148891a6dbfedb2a06095f4)`()` {#interfacePDFLayoutView_1a14f3efe69148891a6dbfedb2a06095f4}

#### `public virtual void `[`vNoteCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a0ec789cfbf923227f63a54df0631c0ac)`()` {#interfacePDFLayoutView_1a0ec789cfbf923227f63a54df0631c0ac}

#### `public virtual bool `[`vInkStart`](PDFLayoutView.md#interfacePDFLayoutView_1acf86abbbcf26cc0dba2a1860c41c2b32)`()` {#interfacePDFLayoutView_1acf86abbbcf26cc0dba2a1860c41c2b32}

#### `public virtual void `[`vInkCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a8ffff42906c033bab862d7328df9b26a)`()` {#interfacePDFLayoutView_1a8ffff42906c033bab862d7328df9b26a}

#### `public virtual void `[`vInkEnd`](PDFLayoutView.md#interfacePDFLayoutView_1ab25f06ce15a86d4ec598c57b84260105)`()` {#interfacePDFLayoutView_1ab25f06ce15a86d4ec598c57b84260105}

#### `public virtual bool `[`vPolygonStart`](PDFLayoutView.md#interfacePDFLayoutView_1a1f680d836661d0fa91f1996cdb9d915a)`()` {#interfacePDFLayoutView_1a1f680d836661d0fa91f1996cdb9d915a}

#### `public virtual void `[`vPolygonCancel`](PDFLayoutView.md#interfacePDFLayoutView_1acdbb6aaf9609ebca045164c8f37dd24e)`()` {#interfacePDFLayoutView_1acdbb6aaf9609ebca045164c8f37dd24e}

#### `public virtual void `[`vPolygonEnd`](PDFLayoutView.md#interfacePDFLayoutView_1ab94ce36e95f95cbdc8b51c75f6ea7e55)`()` {#interfacePDFLayoutView_1ab94ce36e95f95cbdc8b51c75f6ea7e55}

#### `public virtual bool `[`vPolylineStart`](PDFLayoutView.md#interfacePDFLayoutView_1ac6a722cc9097c43f9b094e574696ca5c)`()` {#interfacePDFLayoutView_1ac6a722cc9097c43f9b094e574696ca5c}

#### `public virtual void `[`vPolylineCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a0584b7222f1e6b9051cbd39fb9aa5c34)`()` {#interfacePDFLayoutView_1a0584b7222f1e6b9051cbd39fb9aa5c34}

#### `public virtual void `[`vPolylineEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a73a208c2ec160db28e52e3ba113cfab0)`()` {#interfacePDFLayoutView_1a73a208c2ec160db28e52e3ba113cfab0}

#### `public virtual bool `[`vLineStart`](PDFLayoutView.md#interfacePDFLayoutView_1a4fa03e8abc38c426470d30709aacd525)`()` {#interfacePDFLayoutView_1a4fa03e8abc38c426470d30709aacd525}

#### `public virtual void `[`vLineCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a3665b0a31477262c42e879444a6b7554)`()` {#interfacePDFLayoutView_1a3665b0a31477262c42e879444a6b7554}

#### `public virtual void `[`vLineEnd`](PDFLayoutView.md#interfacePDFLayoutView_1ab19d10618d175ae192475ec074932464)`()` {#interfacePDFLayoutView_1ab19d10618d175ae192475ec074932464}

#### `public virtual bool `[`vRectStart`](PDFLayoutView.md#interfacePDFLayoutView_1a3fe2a26f9fa9fafd62716bcedda4d8e1)`()` {#interfacePDFLayoutView_1a3fe2a26f9fa9fafd62716bcedda4d8e1}

#### `public virtual void `[`vRectCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a43c8190c9c52dcaaa517cddd3b3b10f8)`()` {#interfacePDFLayoutView_1a43c8190c9c52dcaaa517cddd3b3b10f8}

#### `public virtual void `[`vRectEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a277c8f6b14942f43e1aa3598ced84c7d)`()` {#interfacePDFLayoutView_1a277c8f6b14942f43e1aa3598ced84c7d}

#### `public virtual bool `[`vEllipseStart`](PDFLayoutView.md#interfacePDFLayoutView_1ac0c3453f7284308ed2fc7f130e8cfbdd)`()` {#interfacePDFLayoutView_1ac0c3453f7284308ed2fc7f130e8cfbdd}

#### `public virtual void `[`vEllipseCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a087f48bd67671f84e61c65be05b2bc7b)`()` {#interfacePDFLayoutView_1a087f48bd67671f84e61c65be05b2bc7b}

#### `public virtual void `[`vEllipseEnd`](PDFLayoutView.md#interfacePDFLayoutView_1ab07b9c0105dd8496d8fe5be7a90a17ed)`()` {#interfacePDFLayoutView_1ab07b9c0105dd8496d8fe5be7a90a17ed}

#### `public virtual BOOL `[`vImageStart`](PDFLayoutView.md#interfacePDFLayoutView_1aef2b5466683fa1b5159ab508fa323735)`()` {#interfacePDFLayoutView_1aef2b5466683fa1b5159ab508fa323735}

#### `public virtual void `[`vImageCancel`](PDFLayoutView.md#interfacePDFLayoutView_1a943b276772d856ee8363222e81a69ed9)`()` {#interfacePDFLayoutView_1a943b276772d856ee8363222e81a69ed9}

#### `public virtual void `[`vImageEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a0c1436527f4378af2355111f3e974057)`()` {#interfacePDFLayoutView_1a0c1436527f4378af2355111f3e974057}

#### `public virtual BOOL `[`useTempImage`](PDFLayoutView.md#interfacePDFLayoutView_1a132a8a318bbd3c87944f490b3a43aeca)`()` {#interfacePDFLayoutView_1a132a8a318bbd3c87944f490b3a43aeca}

#### `public virtual bool `[`vEditboxStart`](PDFLayoutView.md#interfacePDFLayoutView_1a29fe9c1363860389160aba7ad4234812)`()` {#interfacePDFLayoutView_1a29fe9c1363860389160aba7ad4234812}

#### `public virtual void `[`vEditboxCancel`](PDFLayoutView.md#interfacePDFLayoutView_1aa22e18e75b2bab2f5852b0c94eb88dd3)`()` {#interfacePDFLayoutView_1aa22e18e75b2bab2f5852b0c94eb88dd3}

#### `public virtual void `[`vEditboxEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a2cfe6f5f13767a6d66f7198f442d77d9)`()` {#interfacePDFLayoutView_1a2cfe6f5f13767a6d66f7198f442d77d9}

#### `public virtual void `[`vAnnotPerform`](PDFLayoutView.md#interfacePDFLayoutView_1a2a6c956f07d86e3940dd04145618f60d)`()` {#interfacePDFLayoutView_1a2a6c956f07d86e3940dd04145618f60d}

#### `public virtual void `[`vAnnotRemove`](PDFLayoutView.md#interfacePDFLayoutView_1a2e59c97e1610b0dec34e7d4f7b3df6ce)`()` {#interfacePDFLayoutView_1a2e59c97e1610b0dec34e7d4f7b3df6ce}

#### `public virtual void `[`vAnnotEnd`](PDFLayoutView.md#interfacePDFLayoutView_1a7da2a833cf1d5cb229623dea4768f5f5)`()` {#interfacePDFLayoutView_1a7da2a833cf1d5cb229623dea4768f5f5}

#### `public virtual `[`RDPDFAnnot`](RDPDFAnnot.md)` * `[`vGetTextAnnot:x:`](PDFLayoutView.md#interfacePDFLayoutView_1aa1ca8ae8cb15412118f846452ab58b02)`(int,int y)` {#interfacePDFLayoutView_1aa1ca8ae8cb15412118f846452ab58b02}

#### `public virtual void `[`vAddTextAnnot:x:y:text:`](PDFLayoutView.md#interfacePDFLayoutView_1a2da6a997230a45ef494c1151b4b993fd)`(int,int,NSString *,NSString * subject)` {#interfacePDFLayoutView_1a2da6a997230a45ef494c1151b4b993fd}

#### `public virtual void `[`vGetPos:`](PDFLayoutView.md#interfacePDFLayoutView_1a0249d4f1a055bf9dc9c93c4328cd3037)`(RDVPos * pos)` {#interfacePDFLayoutView_1a0249d4f1a055bf9dc9c93c4328cd3037}

#### `public virtual void `[`vGetPos:x:y:`](PDFLayoutView.md#interfacePDFLayoutView_1ab743284982ca68495cffae297f019f62)`(RDVPos * pos,int x,int y)` {#interfacePDFLayoutView_1ab743284982ca68495cffae297f019f62}

#### `public virtual void `[`vGoto:`](PDFLayoutView.md#interfacePDFLayoutView_1af4e285c431005411275ee7b4f3b88f1f)`(int pageno)` {#interfacePDFLayoutView_1af4e285c431005411275ee7b4f3b88f1f}

#### `public virtual void `[`vUndo`](PDFLayoutView.md#interfacePDFLayoutView_1a72119d52688744a959616fdfa5d995d5)`()` {#interfacePDFLayoutView_1a72119d52688744a959616fdfa5d995d5}

#### `public virtual void `[`vRedo`](PDFLayoutView.md#interfacePDFLayoutView_1a7d8dbe7d26579129bbea9e2efba0dfcc)`()` {#interfacePDFLayoutView_1a7d8dbe7d26579129bbea9e2efba0dfcc}

#### `public virtual void `[`vClearOP`](PDFLayoutView.md#interfacePDFLayoutView_1a01b9693f91041a1bd72e5133283ab0df)`()` {#interfacePDFLayoutView_1a01b9693f91041a1bd72e5133283ab0df}

#### `public virtual void `[`PDFSetGBColor:`](PDFLayoutView.md#interfacePDFLayoutView_1a0fbe22592cb0f2ca65e1451ac630d652)`(int color)` {#interfacePDFLayoutView_1a0fbe22592cb0f2ca65e1451ac630d652}

#### `public virtual void `[`setDoubleTapZoomMode:`](PDFLayoutView.md#interfacePDFLayoutView_1adb9f24cd924d8af190cb3399ab0127bd)`(int mode)` {#interfacePDFLayoutView_1adb9f24cd924d8af190cb3399ab0127bd}

#### `public virtual void `[`vUpdateAnnotPage`](PDFLayoutView.md#interfacePDFLayoutView_1ac05bf1a520af0da700baf818ee971dbe)`()` {#interfacePDFLayoutView_1ac05bf1a520af0da700baf818ee971dbe}

#### `public virtual void `[`vUpdatePage:`](PDFLayoutView.md#interfacePDFLayoutView_1a9ce679949ac82681730e4e5945e3a020)`(int pageno)` {#interfacePDFLayoutView_1a9ce679949ac82681730e4e5945e3a020}

#### `public virtual void `[`vUpdateRange`](PDFLayoutView.md#interfacePDFLayoutView_1abc371152b2307acb49c786c1e4173d03)`()` {#interfacePDFLayoutView_1abc371152b2307acb49c786c1e4173d03}

#### `public virtual CGFloat `[`vGetPixSize`](PDFLayoutView.md#interfacePDFLayoutView_1a6068219e58833d83ec4e49191f251412)`()` {#interfacePDFLayoutView_1a6068219e58833d83ec4e49191f251412}

#### `public virtual BOOL `[`isModified`](PDFLayoutView.md#interfacePDFLayoutView_1a44b37669eff11a045ca974289af3b389)`()` {#interfacePDFLayoutView_1a44b37669eff11a045ca974289af3b389}

#### `public virtual void `[`setModified:force:`](PDFLayoutView.md#interfacePDFLayoutView_1ada9693008b00d5bf3a7bda83434bdca1)`(BOOL modified,BOOL force)` {#interfacePDFLayoutView_1ada9693008b00d5bf3a7bda83434bdca1}

#### `public virtual BOOL `[`PDFSignField:vp:`](PDFLayoutView.md#interfacePDFLayoutView_1ae3bc14c5166bed20d5bbe302143ea4fd)`(RDVPage *,`[`RDPDFAnnot`](RDPDFAnnot.md)` * annot)` {#interfacePDFLayoutView_1ae3bc14c5166bed20d5bbe302143ea4fd}

#### `public virtual BOOL `[`saveImageFromAnnotAtIndex:atPage:savePath:size:`](PDFLayoutView.md#interfacePDFLayoutView_1ae6064ac5e445b933c72bd137a4791378)`(int index,int pageno,NSString * path,CGSize size)` {#interfacePDFLayoutView_1ae6064ac5e445b933c72bd137a4791378}

#### `public virtual NSString * `[`getImageFromAnnot:`](PDFLayoutView.md#interfacePDFLayoutView_1aea96cdbfa2f7085fdad0df3bdba20493)`(`[`RDPDFAnnot`](RDPDFAnnot.md)` * annot)` {#interfacePDFLayoutView_1aea96cdbfa2f7085fdad0df3bdba20493}

#### `public virtual NSString * `[`emptyImageFromAnnot:`](PDFLayoutView.md#interfacePDFLayoutView_1a6dbb7553a43325208d4ba8a248b6915b)`(`[`RDPDFAnnot`](RDPDFAnnot.md)` * annot)` {#interfacePDFLayoutView_1a6dbb7553a43325208d4ba8a248b6915b}

#### `public virtual NSString * `[`emptyAnnotWithSize:`](PDFLayoutView.md#interfacePDFLayoutView_1ab57fdbc747a391337e84887f420c3176)`(CGSize size)` {#interfacePDFLayoutView_1ab57fdbc747a391337e84887f420c3176}

#### `public virtual BOOL `[`addAttachmentFromPath:`](PDFLayoutView.md#interfacePDFLayoutView_1aa07d9a757059e5e49047ff6e9733a507)`(NSString * path)` {#interfacePDFLayoutView_1aa07d9a757059e5e49047ff6e9733a507}

#### `public virtual BOOL `[`canSaveDocument`](PDFLayoutView.md#interfacePDFLayoutView_1a1442ae273b5e5a94e54247105b565f16)`()` {#interfacePDFLayoutView_1a1442ae273b5e5a94e54247105b565f16}

#### `public virtual void `[`setReadOnly:`](PDFLayoutView.md#interfacePDFLayoutView_1ad2e616c4516ca3543ae3d17df3b634d9)`(BOOL enabled)` {#interfacePDFLayoutView_1ad2e616c4516ca3543ae3d17df3b634d9}

#### `public virtual `[`PDF_RECT`](PDF_RECT.md)` `[`pdfRectFromScreenRect:`](PDFLayoutView.md#interfacePDFLayoutView_1a7009d7ea5893e5ec577849e55bef4a8d)`(CGRect screenRect)` {#interfacePDFLayoutView_1a7009d7ea5893e5ec577849e55bef4a8d}

#### `public virtual CGPoint `[`screenPointsFromPdfPoints:x:y:`](PDFLayoutView.md#interfacePDFLayoutView_1ad793d7c0c5ef659edc7e86dc3d446c4b)`(float,float,int pageNum)` {#interfacePDFLayoutView_1ad793d7c0c5ef659edc7e86dc3d446c4b}

#### `public virtual CGRect `[`screenRectFromPdfRect:left:top:right:bottom:`](PDFLayoutView.md#interfacePDFLayoutView_1af2778049c67472269c6793b4bd8a34ba)`(float,float,float,float,int pageNum)` {#interfacePDFLayoutView_1af2778049c67472269c6793b4bd8a34ba}

#### `public virtual RDVFinder * `[`getView`](PDFLayoutView.md#interfacePDFLayoutView_1af372d16ae5e9afaa472a6a2d51eb0a17)`()` {#interfacePDFLayoutView_1af372d16ae5e9afaa472a6a2d51eb0a17}

#### `protected `[`RDPDFDoc`](RDPDFDoc.md)` * `[`m_doc`](PDFLayoutView.md#interfacePDFLayoutView_1a2c0b889b802d13398d6ff72d295cc2e6) {#interfacePDFLayoutView_1a2c0b889b802d13398d6ff72d295cc2e6}

#### `protected RDVLayout * `[`m_layout`](PDFLayoutView.md#interfacePDFLayoutView_1a6879646a0d44f04b8f8f65eaf680e616) {#interfacePDFLayoutView_1a6879646a0d44f04b8f8f65eaf680e616}

#### `protected NSTimer * `[`m_timer`](PDFLayoutView.md#interfacePDFLayoutView_1a155c41b75c17067dc75a00e01fea856a) {#interfacePDFLayoutView_1a155c41b75c17067dc75a00e01fea856a}

#### `protected enum `[`LAYOUT_STATUS`](PDFLayoutView.md#interfacePDFLayoutView_1a3e2f67a5acf3528eca60fd18ece4d6f1)` `[`m_status`](PDFLayoutView.md#interfacePDFLayoutView_1a83d75ef140777b722882ae3ff3b6d560) {#interfacePDFLayoutView_1a83d75ef140777b722882ae3ff3b6d560}

#### `protected float `[`m_scale_pix`](PDFLayoutView.md#interfacePDFLayoutView_1a6f5ffa23cfa68ede44fea0a3c0ecc813) {#interfacePDFLayoutView_1a6f5ffa23cfa68ede44fea0a3c0ecc813}

#### `protected float `[`m_zoom`](PDFLayoutView.md#interfacePDFLayoutView_1ac623f74e04092e573d6ae4661fc8131a) {#interfacePDFLayoutView_1ac623f74e04092e573d6ae4661fc8131a}

#### `protected RDVPos `[`m_zoom_pos`](PDFLayoutView.md#interfacePDFLayoutView_1a6d4f5679c3bf965d4245a70f8cadd4bb) {#interfacePDFLayoutView_1a6d4f5679c3bf965d4245a70f8cadd4bb}

#### `protected CGPoint `[`zoomPoint`](PDFLayoutView.md#interfacePDFLayoutView_1a31381d230527022659aa8545725240d8) {#interfacePDFLayoutView_1a31381d230527022659aa8545725240d8}

#### `protected UIView * `[`m_child`](PDFLayoutView.md#interfacePDFLayoutView_1ac26a5827fabf0677e9b30340e6c454d5) {#interfacePDFLayoutView_1ac26a5827fabf0677e9b30340e6c454d5}

#### `protected `[`RDPDFCanvas`](RDPDFCanvas.md)` * `[`m_canvas`](PDFLayoutView.md#interfacePDFLayoutView_1a08dae6f0f5ecf1777b9054dc1c045a27) {#interfacePDFLayoutView_1a08dae6f0f5ecf1777b9054dc1c045a27}

#### `protected id< `[`PDFLayoutDelegate`](#protocolPDFLayoutDelegate-p)` > `[`m_del`](PDFLayoutView.md#interfacePDFLayoutView_1a83fc0e0841ced429e7401f8f55ad585b) {#interfacePDFLayoutView_1a83fc0e0841ced429e7401f8f55ad585b}

#### `protected bool `[`m_modified`](PDFLayoutView.md#interfacePDFLayoutView_1ab0fce4dadf1f481ffdaa0fde31377648) {#interfacePDFLayoutView_1ab0fce4dadf1f481ffdaa0fde31377648}

#### `protected NSTimeInterval `[`m_tstamp`](PDFLayoutView.md#interfacePDFLayoutView_1ac59a363ff7b99ee2454e92c1263bdde9) {#interfacePDFLayoutView_1ac59a363ff7b99ee2454e92c1263bdde9}

#### `protected NSTimeInterval `[`m_tstamp_tap`](PDFLayoutView.md#interfacePDFLayoutView_1ab69f2ab6dcd2accb0c048752f0d28aad) {#interfacePDFLayoutView_1ab69f2ab6dcd2accb0c048752f0d28aad}

#### `protected float `[`m_tx`](PDFLayoutView.md#interfacePDFLayoutView_1aa529b6e211885d8cb35922fd7a7e278e) {#interfacePDFLayoutView_1aa529b6e211885d8cb35922fd7a7e278e}

#### `protected float `[`m_ty`](PDFLayoutView.md#interfacePDFLayoutView_1a5d5f696f8a52ba8bebc4018276499145) {#interfacePDFLayoutView_1a5d5f696f8a52ba8bebc4018276499145}

#### `protected float `[`m_px`](PDFLayoutView.md#interfacePDFLayoutView_1a9f295b691bf5bf86287f3ffb4408f3a7) {#interfacePDFLayoutView_1a9f295b691bf5bf86287f3ffb4408f3a7}

#### `protected float `[`m_py`](PDFLayoutView.md#interfacePDFLayoutView_1a8a5883d04adff5bb75c05880d142c56a) {#interfacePDFLayoutView_1a8a5883d04adff5bb75c05880d142c56a}

#### `protected int `[`m_page_gap`](PDFLayoutView.md#interfacePDFLayoutView_1a2e6fa6d44645040de22b20b7e3b4af01) {#interfacePDFLayoutView_1a2e6fa6d44645040de22b20b7e3b4af01}

#### `protected int `[`m_w`](PDFLayoutView.md#interfacePDFLayoutView_1ad57feb9f8fdb6b4372efeac8b8f39b55) {#interfacePDFLayoutView_1ad57feb9f8fdb6b4372efeac8b8f39b55}

#### `protected int `[`m_h`](PDFLayoutView.md#interfacePDFLayoutView_1ababc86cd799c93a57d83277a575fe13c) {#interfacePDFLayoutView_1ababc86cd799c93a57d83277a575fe13c}

#### `protected int `[`m_cur_page`](PDFLayoutView.md#interfacePDFLayoutView_1a10c42f038e7f06229c2898c0f057c051) {#interfacePDFLayoutView_1a10c42f038e7f06229c2898c0f057c051}

#### `protected RDVSel * `[`m_sel`](PDFLayoutView.md#interfacePDFLayoutView_1a54862b62bb724cebb9540c28d0318fbf) {#interfacePDFLayoutView_1a54862b62bb724cebb9540c28d0318fbf}

#### `protected RDVPos `[`m_sel_pos`](PDFLayoutView.md#interfacePDFLayoutView_1a9c7d9c79b39fc55ef99ecb942c1eecd7) {#interfacePDFLayoutView_1a9c7d9c79b39fc55ef99ecb942c1eecd7}

#### `protected `[`RDPDFInk`](RDPDFInk.md)` * `[`m_ink`](PDFLayoutView.md#interfacePDFLayoutView_1a058ddd6622898f1e255c00ad18ab3e10) {#interfacePDFLayoutView_1a058ddd6622898f1e255c00ad18ab3e10}

#### `protected `[`RDPDFPath`](RDPDFPath.md)` * `[`m_polygon`](PDFLayoutView.md#interfacePDFLayoutView_1adc215d07f2c643b2d80b366ecc717d51) {#interfacePDFLayoutView_1adc215d07f2c643b2d80b366ecc717d51}

#### `protected int `[`m_annot_idx`](PDFLayoutView.md#interfacePDFLayoutView_1a123740c4f5e6578cbd5f0475e2ca22cb) {#interfacePDFLayoutView_1a123740c4f5e6578cbd5f0475e2ca22cb}

#### `protected `[`RDPDFAnnot`](RDPDFAnnot.md)` * `[`m_annot`](PDFLayoutView.md#interfacePDFLayoutView_1aace0edb9ea0c1cf0d563cf1ad7240659) {#interfacePDFLayoutView_1aace0edb9ea0c1cf0d563cf1ad7240659}

#### `protected RDVPos `[`m_annot_pos`](PDFLayoutView.md#interfacePDFLayoutView_1ad4da06632e546987dc8e885ecaf21125) {#interfacePDFLayoutView_1ad4da06632e546987dc8e885ecaf21125}

#### `protected `[`PDF_RECT`](PDF_RECT.md)` `[`m_annot_rect`](PDFLayoutView.md#interfacePDFLayoutView_1afa8b6ec315617177e438aaa890bba60a) {#interfacePDFLayoutView_1afa8b6ec315617177e438aaa890bba60a}

#### `protected int `[`m_note_cur`](PDFLayoutView.md#interfacePDFLayoutView_1a9047378b3fdfd209e1280bf2c9495d35) {#interfacePDFLayoutView_1a9047378b3fdfd209e1280bf2c9495d35}

#### `protected `[`PDF_POINT`](PDF_POINT.md)` * `[`m_lines`](PDFLayoutView.md#interfacePDFLayoutView_1a3eb525c851afa8977574ea20ae27c8ff) {#interfacePDFLayoutView_1a3eb525c851afa8977574ea20ae27c8ff}

#### `protected int `[`m_lines_cnt`](PDFLayoutView.md#interfacePDFLayoutView_1ab14d048204f27dce042596dce47d7e24) {#interfacePDFLayoutView_1ab14d048204f27dce042596dce47d7e24}

#### `protected int `[`m_lines_max`](PDFLayoutView.md#interfacePDFLayoutView_1aee4e9ccaa2d2c04d85952821b0c7c3b9) {#interfacePDFLayoutView_1aee4e9ccaa2d2c04d85952821b0c7c3b9}

#### `protected bool `[`m_lines_drawing`](PDFLayoutView.md#interfacePDFLayoutView_1af804640aeccc276690eeea34601c0845) {#interfacePDFLayoutView_1af804640aeccc276690eeea34601c0845}

#### `protected `[`PDF_POINT`](PDF_POINT.md)` * `[`m_rects`](PDFLayoutView.md#interfacePDFLayoutView_1aa229a0275b3b3597544fb91a95a79abc) {#interfacePDFLayoutView_1aa229a0275b3b3597544fb91a95a79abc}

#### `protected int `[`m_rects_cnt`](PDFLayoutView.md#interfacePDFLayoutView_1aa1f5bfe284de140b448f163a8ecee56b) {#interfacePDFLayoutView_1aa1f5bfe284de140b448f163a8ecee56b}

#### `protected int `[`m_rects_max`](PDFLayoutView.md#interfacePDFLayoutView_1acbec13c834dbdb9a0751b9c99505ca24) {#interfacePDFLayoutView_1acbec13c834dbdb9a0751b9c99505ca24}

#### `protected bool `[`m_rects_drawing`](PDFLayoutView.md#interfacePDFLayoutView_1a9621118a291040b2d606592c95d2be42) {#interfacePDFLayoutView_1a9621118a291040b2d606592c95d2be42}

#### `protected `[`PDF_POINT`](PDF_POINT.md)` * `[`m_ellipse`](PDFLayoutView.md#interfacePDFLayoutView_1aba02feb8801ca4b39e2bb07425f06f2c) {#interfacePDFLayoutView_1aba02feb8801ca4b39e2bb07425f06f2c}

#### `protected int `[`m_ellipse_cnt`](PDFLayoutView.md#interfacePDFLayoutView_1ab0c1adb1054820fa429e2f9013f11cd0) {#interfacePDFLayoutView_1ab0c1adb1054820fa429e2f9013f11cd0}

#### `protected int `[`m_ellipse_max`](PDFLayoutView.md#interfacePDFLayoutView_1ae163bb046cb33eab5c9aafaa7adeabab) {#interfacePDFLayoutView_1ae163bb046cb33eab5c9aafaa7adeabab}

#### `protected bool `[`m_ellipse_drawing`](PDFLayoutView.md#interfacePDFLayoutView_1a2a4f4bbf177753c3ccbc151db8140d30) {#interfacePDFLayoutView_1a2a4f4bbf177753c3ccbc151db8140d30}

#### `protected BOOL `[`readOnlyEnabled`](PDFLayoutView.md#interfacePDFLayoutView_1a9a9adc644fffcc42e47ac804e14cf1eb) {#interfacePDFLayoutView_1a9a9adc644fffcc42e47ac804e14cf1eb}

#### `protected UIImage * `[`m_aimg`](PDFLayoutView.md#interfacePDFLayoutView_1ac34717306cc61808804cbacce480102d) {#interfacePDFLayoutView_1ac34717306cc61808804cbacce480102d}

#### `protected `[`RDPDFDocImage`](RDPDFDocImage.md)` * `[`m_dimg`](PDFLayoutView.md#interfacePDFLayoutView_1a48d32747030c9e4aede5abcae5627dab) {#interfacePDFLayoutView_1a48d32747030c9e4aede5abcae5627dab}

#### `protected BOOL `[`isResizing`](PDFLayoutView.md#interfacePDFLayoutView_1a92776549a3b4b1c0695eeac86e0857e0) {#interfacePDFLayoutView_1a92776549a3b4b1c0695eeac86e0857e0}

#### `protected BOOL `[`isRotating`](PDFLayoutView.md#interfacePDFLayoutView_1ac271ddcccbf6038d1bb7c0ee22f1581c) {#interfacePDFLayoutView_1ac271ddcccbf6038d1bb7c0ee22f1581c}

#### `protected BOOL `[`isDecelerating`](PDFLayoutView.md#interfacePDFLayoutView_1afad55d8c53cdcefdd39d71210d9719d9) {#interfacePDFLayoutView_1afad55d8c53cdcefdd39d71210d9719d9}

#### `protected BOOL `[`isAnimating`](PDFLayoutView.md#interfacePDFLayoutView_1ad9b12da3b209950e56f3e6c3df646f6a) {#interfacePDFLayoutView_1ad9b12da3b209950e56f3e6c3df646f6a}

#### `protected BOOL `[`singlePage`](PDFLayoutView.md#interfacePDFLayoutView_1a3f7681500ade5c02a246713b99de9171) {#interfacePDFLayoutView_1a3f7681500ade5c02a246713b99de9171}

#### `protected BOOL `[`doublePage`](PDFLayoutView.md#interfacePDFLayoutView_1a84f1c821c15b7044ae60c71631e493c0) {#interfacePDFLayoutView_1a84f1c821c15b7044ae60c71631e493c0}

#### `protected BOOL `[`firstPageSingle`](PDFLayoutView.md#interfacePDFLayoutView_1a3049552c653018d02aa46859b13fc0e5) {#interfacePDFLayoutView_1a3049552c653018d02aa46859b13fc0e5}

#### `protected CGPoint `[`touchBeginPoint`](PDFLayoutView.md#interfacePDFLayoutView_1acb2cfc0e152064542d20329b427ae496) {#interfacePDFLayoutView_1acb2cfc0e152064542d20329b427ae496}

#### `protected CGPoint `[`touchPoint`](PDFLayoutView.md#interfacePDFLayoutView_1aba178d4cc82fcc750fe399a27c444c97) {#interfacePDFLayoutView_1aba178d4cc82fcc750fe399a27c444c97}

#### `protected CGPoint `[`touchEndPoint`](PDFLayoutView.md#interfacePDFLayoutView_1acebcbd0b76d5fb5a4b3743afa668e8a4) {#interfacePDFLayoutView_1acebcbd0b76d5fb5a4b3743afa668e8a4}

#### `protected CGPoint `[`animatePoint`](PDFLayoutView.md#interfacePDFLayoutView_1a60e329f6bdb3fa9a5a73b4a3b5f1b1fe) {#interfacePDFLayoutView_1a60e329f6bdb3fa9a5a73b4a3b5f1b1fe}

#### `protected NSTimeInterval `[`m_doubleTapTime`](PDFLayoutView.md#interfacePDFLayoutView_1a1e04814b5cffd53ca21e462ff140c5b8) {#interfacePDFLayoutView_1a1e04814b5cffd53ca21e462ff140c5b8}

#### `protected int `[`m_doubleTapCount`](PDFLayoutView.md#interfacePDFLayoutView_1a70164b4734b1851fb2098e9fd224093f) {#interfacePDFLayoutView_1a70164b4734b1851fb2098e9fd224093f}

#### `protected NSDate * `[`touchBeginTime`](PDFLayoutView.md#interfacePDFLayoutView_1a6ddb5322cb537daf32e387f63e671480) {#interfacePDFLayoutView_1a6ddb5322cb537daf32e387f63e671480}

#### `protected NSDate * `[`touchEndTime`](PDFLayoutView.md#interfacePDFLayoutView_1a5f7c8a4d2466699612e43ba25e0d77b6) {#interfacePDFLayoutView_1a5f7c8a4d2466699612e43ba25e0d77b6}

#### `protected int `[`begin_touch_page`](PDFLayoutView.md#interfacePDFLayoutView_1a8bec4d10a9b994ab1709ed65d789def0) {#interfacePDFLayoutView_1a8bec4d10a9b994ab1709ed65d789def0}

#### `protected int `[`doubleTapZoomMode`](PDFLayoutView.md#interfacePDFLayoutView_1a424f31acab89504bd11b6fa324e6bff4) {#interfacePDFLayoutView_1a424f31acab89504bd11b6fa324e6bff4}

#### `protected int `[`readerBackgroundColor`](PDFLayoutView.md#interfacePDFLayoutView_1a296dc9c3af9a68020488d78992bd73e0) {#interfacePDFLayoutView_1a296dc9c3af9a68020488d78992bd73e0}

#### `protected `[`RDPDFPage`](RDPDFPage.md)` * `[`tappedPage`](PDFLayoutView.md#interfacePDFLayoutView_1a214b9a1c4176bb2dfbdd0e0f0ccf909a) {#interfacePDFLayoutView_1a214b9a1c4176bb2dfbdd0e0f0ccf909a}

