FB3ReaderSite contents is more of the example than of the real code. It defines interfaces consumer application should provide and gives some example classes, implementing this interfaces.

### Interfaces
Defined in [Site/FB3ReaderSiteHead.ts](/Litres/FB3Reader/blob/master/Site/FB3ReaderSiteHead.ts) file
<table>
<tr><th>Interface</th><th>Definition</th><th>Quick description</th></tr>
<tr><td valign="top">
<b><a href="/Litres/FB3Reader/wiki/FB3ReaderSite.IFB3ReaderSite">IFB3ReaderSite</a></b>
</td><td valign="top">

```javascript
interface IFB3ReaderSite {
	Progressor: ILoadProgress;
	Canvas: HTMLElement;
	NotePopup: INotePopup;
	Alert: IAlert;
}
```
</td><td valign="top">The site for the reader, master interface for this module. Provides all the necessary interfaces for the reader to interact with a user.</td></tr>
<tr><td valign="top">
<b><a href="/Litres/FB3Reader/wiki/FB3ReaderSite.ILoadProgress">ILoadProgress</a></b>
</td><td valign="top">

```javascript
interface ILoadProgress {
	HourglassOn(Owner: any, LockUI?: boolean, Message?: string): void;
	Progress(Owner: any, Progress: number): void;
	HourglassOff(Owner: any): void;
	Tick(Owner: any): void;
	Alert: IAlert;
}
```
</td><td valign="top">The way for internal reader mechanics to work with "hourglass", "progress" ans other such stuff.</td></tr>
<tr><td valign="top">
<b><a href="/Litres/FB3Reader/wiki/FB3ReaderSite.IAlert">IAlert</a></b>
</td><td valign="top">

```javascript
export interface IAlert {
	(Message: string): void;
}
```
</td><td valign="top">The way for internal reader mechanics to alert a user in case of some serious error (clone of window.alert())</td></tr>
<tr><td valign="top">
<b><a href="/Litres/FB3Reader/wiki/FB3ReaderSite.INotePopup">INotePopup</a></b>
</td><td valign="top">

```javascript
export interface INotePopup {
	(NoteBody: FB3DOM.InnerHTML): void;
}
```
</td><td valign="top">When the Reader will want to show the footnote in the poup-up window, it will call this</td></tr>
</table>

### Classes
Defined in [Site/FB3ReaderSite.ts](/Litres/FB3Reader/blob/master/Site/FB3ReaderSite.ts) file
<table>
<tr><th>Class</th><th>Implements</th><th>Quick description</th></tr>
<tr><td valign="top">
<b><a href="/Litres/FB3Reader/wiki/FB3ReaderSite.ExampleSite">ExampleSite</a></b>
</td><td valign="top"><a href="/Litres/FB3Reader/wiki/FB3ReaderSite.IFB3ReaderSite">IFB3ReaderSite</a></td><td valign="top">The very basic site for FB3 reader.</td></tr>
<tr><td valign="top">
<b><a href="/Litres/FB3Reader/wiki/FB3ReaderSite.ExampleProgressor">ExampleProgressor</a></b>
</td><td valign="top"><a href="/Litres/FB3Reader/wiki/FB3ReaderSite.ILoadProgress">ILoadProgress</a></td><td valign="top">"Hourglass coursor on" implementation</td></tr>
</table>