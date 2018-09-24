You could change date format for all dates in results. It is using current locale value by default.
```swift
docReaderInstance.processParams.dateFormat = "dd/mm/yyyy"
```
Mask examples:
"dd/mm/yyyy", "mm/dd/yyyy", "dd-mm-yyyy", "mm-dd-yyyy", "dd/mm/yy".
