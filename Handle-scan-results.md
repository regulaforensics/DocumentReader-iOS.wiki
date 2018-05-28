After you completed scanning process you will get `DocumentReaderResult` instance. Result contains different result types: text results, graphic results, JSON results and other. If you know exactly what type of text data you will need to get (see [FieldType enum description](https://github.com/regulaforensics/DocumentReader-iOS/wiki/FieldType-description)), the fastest way to get any information from `DocumentReaderResult` instance is use special functions:

### Swift
```swift
// Get full name
resultInstance.getTextFieldValueByType(fieldType: .ft_Surname_And_Given_Names)
// Get date of birth
resultInstance.getTextFieldValueByType(fieldType: .ft_Date_of_Birth)
// Get document number
resultInstance.getTextFieldValueByType(fieldType: .ft_Document_Number)
```

### Objective C
```objective-c
// Get full name
NSString *name = [resultInstance getTextFieldValueByTypeWithFieldType:FieldTypeFt_Surname_And_Given_Names];
// Get date of birth
NSString *dateOfBirth = [resultInstance getTextFieldValueByTypeWithFieldType:FieldTypeFt_Date_of_Birth];
// Get document number
NSString *documentNumber = [resultInstance getTextFieldValueByTypeWithFieldType:FieldTypeFt_Document_Number];
```

Also you could get images from graphic fields by that way:

### Swift
```swift
// Get document front side image
resultInstance.getGraphicFieldImageByType(fieldType: .gf_DocumentFront, source: .rawImage)
// Get cropped portrait image
resultInstance.result.getGraphicFieldImageByType(fieldType: .gf_Portrait)
```

### Objective C
```objective-c
// Get document front side image
[resultInstance getGraphicFieldImageByTypeWithFieldType:GraphicFieldTypeGf_DocumentFront source:ResultTypeRawImage];
// Get cropped portrait image
[resultInstance getGraphicFieldImageByTypeWithFieldType:GraphicFieldTypeGf_Portrait];
```

You could go through all text fields, `DocumentReaderTextField` instances. DocumentReaderTextField instance contains different DocumentReaderValue instances from different sources (MRZ, OCR, Barcode, RFID). So to get values faster you can use getTextFieldValueByType function:

### Swift
```swift
for textField in result.textResult.fields {
    guard let value = result.getTextFieldValueByType(fieldType: textField.fieldType, lcid: textField.lcid) else { continue }
    print("Field type name: \(textField.fieldName), value: \(value)")
}
```

### Objective C
```objective-c
for (DocumentReaderTextField *textField in result.textResult.fields) {
     NSString *value = [result getTextFieldValueByTypeWithFieldType:textField.fieldType lcid:textField.lcid];
     NSLog(@"Field type name: %@, value: %@", textField.fieldName, value);
}
```