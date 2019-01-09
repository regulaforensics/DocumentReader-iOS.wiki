

**Scenario** is the **main setting** for DocumentReader SDK. It controls all scanning process of Core framework. Depending on the selected scenario Core will be working in different ways. The set of available scenarios is different for each Core type. To get the list, please, use following code **after initialization**:

```swift
//Getting current processing scenario
let current: String = docReader.processParams.scenario

//List of available scenarios for current Core
docReaderInstance.availableScenarios

//Set the scenario value
docReaderInstance.processParams.scenario = "Mrz"
```


Class  `Scenario`  contains two main properties:

-   **identifier**  - string identifier, you should use it to set scenario for DocumentReader SDK.
-   **scenarioDescription**  - description of scenario that describe how that scenario could be used.

Comparison table of available scenarios vs results is below

| Scenario name| Multiple pages processing | Document location | MRZ OCR | Barcode data | Document type | Visual zone OCR| Graphic fields  | Credit card data |
| :---         | :---:                         | :---:               | :---:            | :---:            | :---:            | :---:            | :---:   | :---:            |
| **Locate**| A | X |  | |  | |  | |  |
| **Mrz**|  |  |X  |  |  |  |  |  |  |
| **MrzOrLocate**|  |O  |O  |  |  |  |  |  |  |
| **MrzAndLocatee**| A|  X| X |  |  |  |  |  |  |
| **Barcode**|  |  |  |X  |  |  |  |  |  |
| **MrzOrBarcode**|  |  | O | O |  |  |  |  |  |
| **MrzOrOcr**| A |  O| O |  | O | O | O | 
| **MrzOrBarcodeOrOcr** |  | O |O  |O  |O  | O | O |
| **LocateVisual_And_MrzOrOcr** | A|  X| O |  |O  | O | O |
| **DocType**| A  | O |O  |  | X |  | O |
| **Ocr**| A | X | O |  | X |X  | O |  
| **FullProcess**| A | X | O |O  | X | O | X |
| **CreditCard**|   | X |  |  |  |  |  |X 
| **Id3Rus**| A | X | O |  | X |X  | O | 

**A** - the option is available for this scenario.

**Empty** - the result type is not included in processing list and won't be available

**O** - the result type is not mandatory to reach COMPLETED state. Might be available, when processing is finished.

**X** - the result type is mandatory to reach COMPLETED state and will always be available when processing is finished.

Comparison table of available scenarios vs Cores is below:

| Core name | MrzOrBarcodeOrOcr | FullProcess | CreditCard | Mrz | Barcode | Locate | Ocr | DocType | MrzOrBarcode | MrzOrLocate | MrzAndLocate | MrzOrOcr | LocateVisual_And_MrzOrOcr | Id3Rus |
| :---         | :---:                         | :---:               | :---:            | :---:            | :---:            | :---:            | :---:   | :---:            | :---: | :---: | :---: | :---: | :---: |:---: |
| **Bounds**   | | | | | | X | | ||||||
| **MRZ**   | | | | X | | X | | || X | X |||
| **Barcode**   | | | | | X | | | ||||||
| **MRZBarcode**   | | | | X | X | X | | | X | X | X |||
| **OCR**  | | | | X | | X | X | X || X | X | X | X | X |
| **Full**   | X | X | | X | X | X | X | X | X | X | X | X | X | X |
| **BankCard**  | | | X | | | X | | ||||||