After scanning process is completed, `DocumentReaderResult` instance will be received. Result contains different result types:
* **document type result** ([_documentType_](#document-type-result));
* **text result** ([_textResult_](#text-result));
* **graphic result** ([_graphicResult_](#graphic-result));
* **JSON result** ([_jsonResult_](#json-result));
* **position of document blank result** (_documentPosition_);
* **position of found Barcode result** (_barcodePosition_);
* **image quality group result** ([_imageQualityGroup_](#image-quality-group));
* **overall result** (_overallResult_). It's a summary of all results, one of `CheckResult` enumeration values. If at least one result status was negative, overall result will be negative.
* **resolution type result** (_resolutionType_). It's an image resolution, one of `ResolutionType` enumeration values.

## Document Type Result
These parameters are presented in `DocumentReaderDocumentType` class.

Parameter | Description
--- | ---
**name** | Document type name
**documentID** | Document type numeric code
**ICAOCode** | Document issuing country ICAO Code
**FDSID** | Stores additional document information
**dType** | Document type, one of `diDocType` enumeration values
**dFormat** | Document format. Identifiers determine document geometric format according ISO/IEC 7810
**dMRZ** | Flag for MRZ presence on document
**dDescription** | Document description text
**dYear** | Document issue year
**dCountryName** | Document issuing country name

## Text Result
These parameters are presented in `DocumentReaderTextResult` class.

Parameter | Description
--- | ---
**fieldType** | Field logical type, one of [`FieldType`](FieldType-description) values. Enumeration contains identifiers determining the logical type of the text data obtained while reading MRZ, document filling fields and barcodes
**fieldName** | Title of the `fieldType`
**lcid** | ID of language-culture to differentiate one field of the same type from another (for example Belarus Passport Page # 31 – Belarusian and Russian fields of the same type). `LCID` enumeration contains available enumeration values
**lcidName** | Title of the `lcid`
**sourceType** | Identifies zone whence data was extracted. `ResultType` enumeration contains enumeration values
**value** | Value which was obtained
**originalValue** | Checks whether a value has been modified or not and returns the original value
**boundRect** | Field rectangular area coordinates on the image (for document filling fields reading results `visualOCRExtended` (`ResultType` enumeration))
**validity** | Identifies verification result. `FieldVerificationResult` enumeration contains possible conditions
**comparison** | Contains a comparison result of the field value, which is received from several zones
**status** | Stores one of `CheckResult` enumeration which contains identifiers determining the result of a single document security check

## Graphic Result
These parameters are presented in `DocumentReaderGraphicResult` class.

Parameter | Description
--- | ---
**sourceType** | Identifies zone whence data was extracted. `ResultType` class contains enumeration values
**fieldType** | Field logical type, one of `GraphicFieldType` values. Enumeration contains identifiers determining the logical type of the graphic data obtained while reading document filling fields or barcodes
**fieldName** | Title of the `fieldType`
**boundRect** | Field rectangular area coordinates on the image (for document filling fields reading results `visualOCRExtended` (`ResultType` enumeration))
**value** | Value which was obtained
**lightType** | Light type, one of `GraphicFieldLight` values. Enumeration contains a set of identifiers used for identifying document reader possibilities, specifying lighting schemes for scanning etc.
**lightName** | Title of the `lightType`

## JSON Result
These parameters are presented in `DocumentReaderJsonResult` class.

Parameter | Description
--- | ---
**resultType** | One of `ResultType` enumeration values
**lightType** | Light scheme
**pageIdx** | Contains an index of the document page
**jsonResult** | Entire results in JSON format

## Image Quality Group
These parameters are presented in `ImageQualityGroup` class.

Parameter | Description
--- | ---
**count** | Number of results in the list
**result** | Overall check result, one of `CheckResult`
**imageQualityList** | Array of single check result pointers, which contains **type** (check result type, one of `EImageQualityCheckType` values) and **result** (check result, one of `CheckResult` values)

## Extra Functions

If you know exactly what type of text data you will need to get (see [`FieldType`](FieldType-description) enumeration description), the fastest way to get the information from `DocumentReaderResult` instance is use special functions:

### Swift
```swift
// Get full name
resultInstance.getTextFieldValueByType(fieldType: .ft_Surname_And_Given_Names)
// Get date of birth
resultInstance.getTextFieldValueByType(fieldType: .ft_Date_of_Birth)
// Get document number
resultInstance.getTextFieldValueByType(fieldType: .ft_Document_Number)
```

### Objective-C
```objective-c
// Get full name
NSString *name = [resultInstance getTextFieldValueByTypeWithFieldType:FieldTypeFt_Surname_And_Given_Names];
// Get date of birth
NSString *dateOfBirth = [resultInstance getTextFieldValueByTypeWithFieldType:FieldTypeFt_Date_of_Birth];
// Get document number
NSString *documentNumber = [resultInstance getTextFieldValueByTypeWithFieldType:FieldTypeFt_Document_Number];
```

Also you can get images from [graphic fields](#graphic-result) by this way:

### Swift
```swift
// Get document front side image
resultInstance.getGraphicFieldImageByType(fieldType: .gf_DocumentFront, source: .rawImage)
// Get cropped portrait image
resultInstance.result.getGraphicFieldImageByType(fieldType: .gf_Portrait)
```

### Objective-C
```objective-c
// Get document front side image
[resultInstance getGraphicFieldImageByTypeWithFieldType:GraphicFieldTypeGf_DocumentFront source:ResultTypeRawImage];
// Get cropped portrait image
[resultInstance getGraphicFieldImageByTypeWithFieldType:GraphicFieldTypeGf_Portrait];
```

You can go through all text fields, [`DocumentReaderTextField`](#text-result) instances. [`DocumentReaderTextField`](#text-result) instance contains different `DocumentReaderValue` instances from different sources (MRZ, OCR, Barcode, RFID). So to get values faster you can use `getTextFieldValueByType` function:

### Swift
```swift
for textField in result.textResult.fields {
    guard let value = result.getTextFieldValueByType(fieldType: textField.fieldType, lcid: textField.lcid) else { continue }
    print("Field type name: \(textField.fieldName), value: \(value)")
}
```

### Objective-C
```objective-c
for (DocumentReaderTextField *textField in result.textResult.fields) {
     NSString *value = [result getTextFieldValueByTypeWithFieldType:textField.fieldType lcid:textField.lcid];
     NSLog(@"Field type name: %@, value: %@", textField.fieldName, value);
}
```