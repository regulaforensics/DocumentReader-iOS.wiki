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

If set, input images will be cropped and saved. Turn on/off image saving:
```swift
docReaderInstanse.processParams.debugSaveCroppedImages = true/false
```

If set, deep logs will be saved (in case of reading problems). Turn on/off logs saving:
```swift
docReaderInstanse.processParams.debugSaveLogs = true/false
```

Allows you to get the path to the folder of the current session. Before using this, enable save logs. Each new session provides different path:
```swift
docReaderInstanse.processParams.sessionLogFolder
```

## Scenario

Set proper scenario. You can find information of how to get available scenarios [here](https://github.com/regulaforensics/DocumentReader-iOS/wiki/Available-Scenarios):
```swift
docReaderInstance.processParams.scenario = "Barcode"
```

## Barcode Types
Set the types of [barcodes](https://github.com/regulaforensics/DocumentReader-iOS/wiki/BarcodeType-description) that you wish to process:
```swift
docReaderInstance.processParams.barcodeTypes = [BarcodeType.Aztec.rawValue, BarcodeType.QR.rawValue]
```

## Filters
Set the list of the document ID's to process. All documents will be processed, if empty:
```swift
docReaderInstance.processParams.documentIDList = [-274257313, -2004898043]
```

If you read document which contains MRZ, all fields will be extracted. If you read document with OCR, you can set the list of [field types](https://github.com/regulaforensics/DocumentReader-iOS/wiki/FieldType-description) that you wish to extract, other fields will be skipped during processing.  All fields will be extracted, if the _fieldTypesFilter_ is empty:
```swift
docReaderInstance.processParams.fieldTypesFilter = [FieldType.ft_Date_of_Expiry.rawValue]
```