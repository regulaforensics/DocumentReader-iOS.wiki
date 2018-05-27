After [Initialization](https://github.com/regulaforensics/DocumentReader-iOS/wiki/Initialization) and [Setup](https://github.com/regulaforensics/DocumentReader-iOS/wiki/Setup-Scenario) was finished you could start document scanning process:

### Swift
```swift
docReaderInstance.showScanner(self) { (action, result, error) in
    switch action {
    case .cancel:
        print("Cancelled by user")
    case .complete:
        print("Completed")
        guard let result = result else { return }
        print("Result class: \(result)")
    case .error:
        print("Error: \(error)")
    case .process:
        guard let result = result else { return }
        print("Scaning not finished. Result: \(result)")
    }
}
```

### Objective C
```objective-c
[self.docReader showScanner:self completion:^(enum DocReaderAction action, DocumentReaderResults * _Nullable result, NSString * _Nullable error) {
    switch (action) {
        case DocReaderActionCancel: {
            NSLog(@"Cancelled by user");
        }
        break;

        case DocReaderActionComplete: {
            NSLog(@"Completed");
            NSLog(@"Result class: %@", result);
        }
        break;

        case DocReaderActionError: {
            NSLog(@"Error string: %@", error);
        }
        break;

        case DocReaderActionProcess: {
            NSLog(@"Scaning not finished. Result: %@", result);
        }
        break;
        default:
        break;
    }
}];
```

During scanning process we return result in completion block from each camera shot with different current action (enum **DocReaderAction**):
* **complete** - scanning process was finished
* **process** - scanning process is not finished, you could get intermediate result from completion block
* **cancel** - scanning was cancelled by user