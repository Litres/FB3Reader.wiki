FB3ReaderSite contents is more of the example than of the real code. It defines interfaces consumer application should provide and gives some example classes, implementing this interfaces.

### Interfaces
``` TypeScript
interface ILoadProgress {
	HourglassOn(Owner: any, Message: string): void;
	Progress(Owner: any, Progress: number): void;
	HourglassOff(Owner: any): void;
	Tick(Owner: any): void;
	Alert: IAlert;
}
```

ILoadProgress is the mechanism for internal reader mechanics to work with "hourglass" mechanics. Say, when the reader engine wants to turn the page and finds that required data is still not loaded, it will try to asyncroneosly load it and will call the provided ILoadProgress instance HourglassOn

### Classes