FB3ReaderSite contents is more of the example than of the real code. It defines interfaces consumer application should provide and gives some example classes, implementing this interfaces.
[ILoadProgress](FB3ReaderSite.ILoadProgress interface)
### Interfaces
<table>
<tr><th>Interface</th><th>Definition</th><th>Quick description</th></tr>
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


</td><td valign="top">Some text</td></tr></table>

#### ILoadProgress
```javascript
interface ILoadProgress {
	HourglassOn(Owner: any, Message?: string): void;
	Progress(Owner: any, Progress: number): void;
	HourglassOff(Owner: any): void;
	Tick(Owner: any): void;
	Alert: IAlert;
}
```

This is the way for internal reader mechanics to work with "hourglass", "progress" ans other such stuff. Say, when the reader engine wants to turn the page and finds that required data is still not loaded, it will try to asyncroneosly load it and will call the provided `ILoadProgress` instance for `HourglassOn` to inform a user some delay is under way. While data is loading some `Progress` or `Tick` may happend, then will be time for `HourglassOff`. In case the loading had failed the `Alert` will be called.

Consumer must implement this interface and provide an instance of it to other classes. You can see ExampleProgressor class (descripted below) to see how it should work.

#### Methods
<dl>
  <dt>HourglassOn(Owner: any, Message?: string): void;</dt>
  <dd>Fired when the reader's member expects (for any reason) the operation to take long. GUI should freeze and show some feedback to the user about the fact that current operation will take some time and the program is not going to respond.
<br>
<b><code>Owner</code></b> - caller instance. As long as internal mechanics of the reader is asynchronous several classes may call <code>HourglassOn</code> and <code>HourglassOff</code> several times. Class should handle that case and remember who have called _on_ and _off_ and really hide hourglass only when ALL caller have ordered to Off (see below).
<br>
<b><code>Message</code></b> - optional plain-text message about the kind of time-consuming activity application is going to perform.
</dd>
  <dt>HourglassOff(Owner: any): void;</dt>
  <dd>Fired when the reader's member has finished time-consuming operations and (it is believed) it is ready to interact in real-time</dd>

</dl>

### Classes