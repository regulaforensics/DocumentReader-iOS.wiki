Database stores the documents' data. It's mandatory to have `db.dat` file if type of the document, OCR zone information should be recognized. If MRZ, Barcode recognition or image cropping are used, there is no need to have the `db.dat` file.

**Note**: After db.dat is added, it'll be unpacked and a few new files will be created.

The options to get the `db.dat` file are presented below.

### Prepare database
For reduce your package size database (`db.dat` file) can be obtained from the network. In order to donwload `db.dat` file you should know its identifier, all database identifiers you can find on https://licensing.regulaforensics.com.
```swift
docReaderInsance.prepareDatabase(databaseID: "Full", progressHandler: { (progress) in
	print(progress.fractionCompleted) // progress block
}) { (successfull, error) in
	print(successfull) // Result state
	print(error) // Error status
}
```
When operation is completed successfully, `db.dat` file will get to resources in the same way as if you add it manually. This operation should be run before initialization process.

### Update database
For getting always the latest version of database you can run autoupdate function:
```swift
docReaderInstance.runAutoUpdate(databaseID: "Full", progressHandler: { (progress) in
	print(progress.fractionCompleted) // progress block
}, completion: { (success, error) in
	print(success) // Result state
	print(error) // Error status
})
```
When operation is completed successfully, `db.dat` file will get to resources after update and will be used in next initialization.

### Add database manually
You can manually add database (`db.dat` file) to the project. First of all, follow the next link [licensing.regulaforensics.com](https://licensing.regulaforensics.com/), select page "Databases" and download `db.dat` file. After this add `db.dat` file to your project in the same way as `regula.license` file.