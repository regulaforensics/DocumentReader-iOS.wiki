The **DocumentReader** initialization **works** fully **offline**. It simply use license file that you can get here: [licensing.regulaforensics.com](https://licensing.regulaforensics.com/). You should add that file to your project.
### Swift
```swift
guard let dataPath = Bundle.main.path(forResource: "regula.license", ofType: nil) else { return }
guard let licenseData = try? Data(contentsOf: URL(fileURLWithPath: dataPath)) else { return }

let docReader = DocReader()

docReader.initilizeReader(license: licenseData) { (successfull, error) in
    if successfull {
        // DocumentReader successfully initialized
    } else {
        // DocumentReader not initialized
        print(error)
    }
}
```

### Objective-C
```objective-c
NSString *dataPath = [[NSBundle mainBundle] pathForResource:@"regula.license" ofType:nil];
NSData *licenseData = [NSData dataWithContentsOfFile:dataPath];

ProcessParams *params = [[ProcessParams alloc] init];
DocReader *docReader = [[DocReader alloc] initWithProcessParams:params] ;

[docReader initilizeReaderWithLicense:licenseData completion:^(BOOL successful, NSString * _Nullable error ) {
    if (successful) {
        // DocumentReader successfully initialized
    } else {
        // DocumentReader not initialized
        NSLog(@"%@", error);
    }
}];
```