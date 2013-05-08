FB3ReaderSite contents is more of the example than of the real code. It defines interfaces consumer application should provide and gives some example classes, implementing this interfaces.

### Interfaces
Defined in [Site/FB3ReaderSiteHead.ts](/Litres/FB3Reader/blob/master/Site/FB3ReaderSite.ts) file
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
	HourglassOn(Owner: any, Message?: string): void;
	Progress(Owner: any, Progress: number): void;
	HourglassOff(Owner: any): void;
	Tick(Owner: any): void;
	Alert: IAlert;
}
```
</td><td valign="top">The way for internal reader mechanics to work with "hourglass", "progress" ans other such stuff.</td></tr>
</table>

### Classes