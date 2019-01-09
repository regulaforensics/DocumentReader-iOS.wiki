SDK consists from two frameworks: API and Core.

API framework provides external interface for controlling the process and getting the results.

Core framework provides recognition functionality, where all processing happens. This is internal framework used only by API framework and is not accessible for the developer, but it should be referenced in the project.

There are several variants of Core framework with different recognition capabilities. Depending on features included, framework size differs, so choose appropriate one for your case.

A comparison table of Core framework variants is below.

Variant name | Document location | MRZ OCR |Barcode recognition | Document type recognition | Visual zone OCR | Graphic fields | Credit card recognition
:--- | :---: | :---: | :---: | :---: | :---: | :---: | :---:
**Bounds** | X | | | | | |
**MRZ** | X | X | | | | |
**Barcode** | | | X | | | |
**MRZBarcode** | X | X | X | | | |
**OCR** | X | X | | X | X | X |
**Full** | X | X | X | X | X | X |
**BankCard** | | | | | | | X

**Document location** - document boundaries will be detected and document will be cropped out from the supplied picture.

**MRZ OCR** - Machine Readable Zone lines reading and parsing into separate fields.
  
**Barcode recognition** - reading of 1D and 2D (PDF417, QR, Aztec, Datamatrix) barcodes and automatic parsing into text fields, using included document template specifications if template database is available and document type is identified.

**Document type recognition** - automatic recognition of the document type - no need to select a country, document type and series manually for processing.

**Visual zone OCR** - OCR on the document visual zone text fields based on  document templates included into database.

**Graphic fields** - cropping of graphic fields, like photo and signature, based on templates included into database.  

**Credit card recognition** - OCR of embossed bank card number, date of expiry and holder name.