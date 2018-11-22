## Multipage Processing

Multipage processing allows to read more than one page. Turn on/off multipage:
```swift
docReaderInstance.processParams.multipageProcessing = true/false
```

## Date Format

You can change the format string of displayed dates in the results. Mask examples: "dd/mm/yyyy", "mm/dd/yyyy", "dd-mm-yyyy", "mm-dd-yyyy", "dd/mm/yy":
```swift
docReaderInstance.processParams.dateFormat = "dd-mm-yyyy"
```

## Logs
If set, CORE logs will be written to logcat:
```swift
docReaderInstanse.processParams.logs = true/false
```

If set, input images will be saved (in case of reading problems). Turn on/off images saving:
```swift
docReaderInstanse.processParams.debugSaveImages = true/false
```

If set, deep logs will be saved (in case of reading problems). Turn on/off logs saving:
```swift
docReaderInstanse.processParams.debugSaveLogs = true/false
```

Allows you to get the path to the folder of the current session. Before using this, enable save logs. Each new session provides different path:
```swift
docReaderInstanse.processParams.sessionLogFolder
```

## Default Scenario

Set proper scenario by default. You can find information of how to get available scenarios [here](https://github.com/regulaforensics/DocumentReader-Android/wiki/Available-Scenarios):
```swift
docReaderInstance.processParams.scenario = "Barcode"
```

## Barcode Types
Set the types of barcode that you wish to process:
```swift
docReader.processParams.barcodeTypes = [BarcodeType.Aztec.rawValue, BarcodeType.QR.rawValue]
```