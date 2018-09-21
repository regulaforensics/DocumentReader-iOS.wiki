You could make some customization changes for default camera view:

Show/hide torch button:
```swift
docReaderInstance.customization.showTorchButton = true/false
```

Show/hide close button. You could close camera view manually using docReaderInstance.stopScanner() function:
```swift
docReaderInstance.customization.showCloseButton = true/false
```

Many other settings you could find in customization property:
```swift
docReaderInstance.customization.
```