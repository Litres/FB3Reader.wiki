The top-level logic of working with data is described in <a href="/Litres/FB3Reader/wiki/FB3DOM">FB3DOM</a> section, `FB3DataProvider` works on "physical" level. It takes URL and returns parsed JSON data. Module includes ready-to-use class <a href="/Litres/FB3Reader/wiki/FB3DataProvider.AJAXDataProvider">AJAXDataProvider</a>, based on for web-browser `XMLHttpRequest` mechanic. Consumer may create it's own implementation, relaying on native IO of the OS, for example.

### Interfaces
Defined in [DataProvider/FB3DataProviderHead.ts](/Litres/FB3Reader/blob/master/DataProvider/FB3DataProviderHead.ts) file
<table>
<tr><th>Interface</th><th>Definition</th><th>Quick description</th></tr>
<tr><td valign="top">
<b><a href="/Litres/FB3Reader/wiki/FB3DataProvider.IJsonLoaderFactory">IJsonLoaderFactory</a></b>
</td><td valign="top">

```javascript
export interface IJsonLoaderFactory {
	Request(URL: string,
		Callback: IJSonLoadedCallback,
		Progressor: FB3ReaderSite.ILoadProgress,
		CustomData?: any);
}
```
</td><td valign="top">Abstract JSON data provider</td></tr>
<tr><td valign="top">
<b><a href="/Litres/FB3Reader/wiki/FB3DataProvider.IJSonLoadedCallback">IJSonLoadedCallback</a></b>
</td><td valign="top">

```javascript
export interface IJSonLoadedCallback {
	(Data: any, CustomData?: any): void;
}
```
</td><td valign="top">Describes signature for "JSON ready" callback function</td></tr>
</table>

### Classes
Defined in [DataProvider/FB3AjaxDataProvider.ts](/Litres/FB3Reader/blob/master/FB3AjaxDataProvider.ts) file
<table>
<tr><th>Class</th><th>Implements</th><th>Quick description</th></tr>
<tr><td valign="top">
<b><a href="/Litres/FB3Reader/wiki/FB3DataProvider.AJAXDataProvider">AJAXDataProvider</a></b>
</td><td valign="top"><a href="/Litres/FB3Reader/wiki/FB3DataProvider.IJsonLoaderFactory">IJsonLoaderFactory</a></td>
<td valign="top">Access data with window.XMLHttpRequest</td></tr>
<tr><td valign="top">
<b>AjaxLoader</b>
</td><td valign="top">None
</td><td valign="top">Internal data access realization</td></tr>
</table>