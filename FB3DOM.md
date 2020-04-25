Abstraction over tiny DOM-model. Implements top-level logic of data access

### Interfaces
Defined in [DOM/FB3DOMHead.ts](/Litres/FB3Reader/blob/master/DOM/FB3DOMHead.ts) file
<table>
<tr><th>Interface</th><th>Definition</th><th>Quick description</th></tr>
<tr><td valign="top">
<b><a href="/Litres/FB3Reader/wiki/FB3DOM.IFB3DOM">IFB3DOM</a></b>
</td><td valign="top">

```javascript
interface IFB3DOM extends IFB3Block{
	HyphOn: bool;
	Progressor: FB3ReaderSite.ILoadProgress;
	Alert: FB3ReaderSite.IAlert;
	DataProvider: FB3DataProvider.IJsonLoaderFactory;
	TOC: ITOC[];
	DataChunks: IDataDisposition[];
	Init(HyphOn: bool,
		URL: string,
		OnDone: IIFB3DOMReadyFunc);
	GetHTMLAsync(HyphOn: bool,
		Range: IRange,
		Callback: IDOMTextReadyCallback): void;
}
```
</td><td valign="top">Top-level DOM class. Implements asynchronous yet transparent access to chunked book data. Gives any part of the document as an HTML-fragment with <code>GetHTMLAsync</code>.</td></tr>
<tr><td valign="top">
<b><a href="/Litres/FB3Reader/wiki/FB3DOM.IFB3Block">IFB3Block</a></b>
</td><td valign="top">

```javascript
interface IFB3Block {
	Parent: IFB3Block;
	Chars: number;
	ID: number;
	TagName?: string;
	GetXPID(): string;
	GetHTML(HyphOn: bool, Range: IRange): InnerHTML;
}
```
</td><td valign="top">Basic DOM block (used for both tags and text fragments). Implements reconstruction of HTML from data tree.</td></tr>
<tr><td valign="top">
<b><a href="/Litres/FB3Reader/wiki/FB3DOM.IRange">IRange</a></b>
</td><td valign="top">

```javascript
export interface IRange {
	From: number[];
	To: number[];
}
```
</td><td valign="top">Range definition for HTML-fragment requests.</td></tr>
<tr><td valign="top">
<b>IIFB3DOMReadyFunc</b>
</td><td valign="top">

```javascript
interface IIFB3DOMReadyFunc{ (FB3DOM: IFB3DOM): void }
```
</td><td valign="top">Calling signature for <code>IFB3DOM.Init</code> callback. See <a href="/Litres/FB3Reader/wiki/FB3DOM.IFB3DOM">IFB3DOM</a> for more details.</td></tr>
<tr><td valign="top">
<b>IDOMTextReadyCallback</b>
</td><td valign="top">

```javascript
interface IDOMTextReadyCallback { (HTML: InnerHTML): void; }
```
</td><td valign="top">Calling signature for <code>IFB3DOM.GetHTMLAsync</code> callback. See <a href="/Litres/FB3Reader/wiki/FB3DOM.IFB3DOM">IFB3DOM</a> for more details.</td></tr>
<tr><td valign="top">
<b>InnerHTML</b>
</td><td valign="top">

```javascript
interface InnerHTML extends String {};
```
</td><td valign="top">Just an alias for string, to keep track of where we expect plain text and where we expect html</td></tr>
<tr><td valign="top">
<b>ITOC</b>
</td><td valign="top">

```javascript
interface ITOC {
	t?: string;	// title
	s: number;	// start root node N
	e: number;	// end root node (including)
	c?: ITOC[];	// contents (subitems)
}
```
</td><td valign="top">Definition of the JSON metadata, part Body (see JSON example in <a href="/Litres/FB3Reader/blob/master">120421.toc.js</a>)</td></tr>
<tr><td valign="top">
<b>IDataDisposition</b>
</td><td valign="top">

```javascript
interface IDataDisposition {
	s: number;
	e: number;
	url: string;
	loaded: number; // 0 not loaded, 1 requested, 2 loaded
}
```
</td><td valign="top">Definition of the JSON metadata, description of data chunks. See JSON example in <a href="/Litres/FB3Reader/blob/master">120421.toc.js</a>, Parts block. Additional field <code>loaded</code> is used during internal processing.</td></tr></table>

<h3>Classes</h3>
Defined in <a href="/Litres/FB3Reader/blob/master/DOM/FB3DOMBlock.ts">DOM/FB3DOMBlock.ts</a> file
<table>
<tr><th>Class</th><th>Implements</th><th>Quick description</th></tr>
<tr><td valign="top">
<b>FB3Tag</b>
</td><td valign="top"><a href="/Litres/FB3Reader/wiki/FB3DOM.IFB3Block">IFB3Block</a>
</td><td valign="top">Base tree tag. Can map itself (completely and partially) to HTML with <code>GetHTML</code> function</td></tr>
<tr><td valign="top">
<b>FB3Text</b>
</td><td valign="top"><a href="/Litres/FB3Reader/wiki/FB3DOM.IFB3Block">IFB3Block</a></td><td valign="top">Text node implementation. Keep in mind: internally every word is a separate object.</td></tr>
</table>

Defined in <a href="/Litres/FB3Reader/blob/master/DOM/FB3DOM.ts">DOM/FB3DOM.ts</a> file
<table>
<tr><th>Class</th><th>Implements</th><th>Quick description</th></tr>
<tr><td valign="top">
<b>DOM</b>
</td><td valign="top"><a href="/Litres/FB3Reader/wiki/FB3DOM.IFB3DOM">IFB3DOM</a>
</td><td valign="top">Async, partyally loadable DOM implementation class. See interface description for more details.</td></tr>
</table>