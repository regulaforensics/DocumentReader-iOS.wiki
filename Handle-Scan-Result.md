After you completed scanning process you will get `DocumentReaderResult` instance. Result contains different result types: text results, graphic results, JSON results and other. If you know exactly what type of text data you will need to get (see [FieldType enum description](https://github.com/regulaforensics/DocumentReader-iOS/wiki/FieldType-description)), the fastest way to get any information from `DocumentReaderResult` instance is use special functions:

### Swift
```swift
resultInstance.getTextFieldValueByType(fieldType: .ft_Surname_And_Given_Names) // Get person name
resultInstance.getTextFieldValueByType(fieldType: .ft_Date_of_Birth) // Get person date of birth
resultInstance.getTextFieldValueByType(fieldType: .ft_Document_Number) // Get document number
```

### Objective C
```objective-c
NSString *name = [resultInstance getTextFieldValueByTypeWithFieldType:FieldTypeFt_Surname_And_Given_Names]; // Get person name
NSString *dateOfBirth = [resultInstance getTextFieldValueByTypeWithFieldType:FieldTypeFt_Date_of_Birth]; // Get person date of birth
NSString *documentNumber = [resultInstance getTextFieldValueByTypeWithFieldType:FieldTypeFt_Document_Number]; // Get document number
```

Also you could get images from graphic fields by that way:

### Swift
```swift
resultInstance.getGraphicFieldImageByType(fieldType: .gf_DocumentFront, source: .rawImage) // Get document front side
resultInstance.result.getGraphicFieldImageByType(fieldType: .gf_Portrait) // Get cropped portrait image
```

### Objective C
```objective-c
[resultInstance getGraphicFieldImageByTypeWithFieldType:GraphicFieldTypeGf_DocumentFront source:ResultTypeRawImage]; // Get document front side
[resultInstance getGraphicFieldImageByTypeWithFieldType:GraphicFieldTypeGf_Portrait]; // Get cropped portrait image
```

You could go through all text fields, `DocumentReaderTextField` instances. DocumentReaderTextField instance contains different DocumentReaderValue instances from different sources (MRZ, OCR and other). So for get values faster you could use getTextFieldValueByType function:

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