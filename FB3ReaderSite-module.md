FB3ReaderSite contents is more of the example than of the real code. It defines interfaces consumer application should provide and gives some example classes, implementing this interfaces.

### Interfaces
``` TypeScript
export interface ILoadProgress {
	HourglassOn(Owner: any, Message: string): void;
	Progress(Owner: any, Progress: number): void;
	HourglassOff(Owner: any): void;
	Tick(Owner: any): void;
	Alert: IAlert;
}
```

### Classes