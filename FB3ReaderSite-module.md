FB3ReaderSite contents is more of the example than of the real code. It defines interfaces consumer application should provide and gives some example classes, implementing this interfaces.

### Interfaces
##### ILoadProgress
``` TypeScript
interface ILoadProgress {
	HourglassOn(Owner: any, Message: string): void;
	Progress(Owner: any, Progress: number): void;
	HourglassOff(Owner: any): void;
	Tick(Owner: any): void;
	Alert: IAlert;
}
```

This is the way for internal reader mechanics to work with "hourglass", "progress" ans other such stuff. Say, when the reader engine wants to turn the page and finds that required data is still not loaded, it will try to asyncroneosly load it and will call the provided `ILoadProgress` instance for `HourglassOn` to inform a user some delay is under way. While data is loading some `Progress` or `Tick` may happend, then will be time for `HourglassOff`. In case the loading had failed the `Alert` will be called.

Consumer must implement this interface and provide an instance of it to other classes. You can see ExampleProgressor class (descripted below) to see how it should work.

##### Methods
* **HourglassOn** - fired when the reader expects (for any reason) the operation to take long. GUI should freese and show some feedback to the user about the fact that current operation will take some time
* **HourglassOff** - fired when the reader has finished time-consuming operations and (it is believed) it is ready to interact in real-time.
### Classes