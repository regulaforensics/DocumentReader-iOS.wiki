# Database prepare and update

### Prepare database
For reduce your package size database (db.dat file) can be obtained from network. For donwload db.dat file you should know his identifier, all database identifiers you could find on https://licensing.regulaforensics.com.
```swift
docReaderInsance.prepareDatabase(databaseID: "Full", progressHandler: { (progress) in
	print(progress.fractionCompleted) // progress block
}) { (successfull, error) in
	print(successfull) // Result state
	print(error) // Error status
}
```
When operation completed with successful status db.dat file will get to resources as the same way as you adding it manually. This operation should be run before initialization process.

### Update database
For gets always updated version of database you could run autoupdate function:
```swift
docReaderInstance.runAutoUpdate(databaseID: "Full", progressHandler: { (progress) in
	print(progress.fractionCompleted) // progress block
}, completion: { (success, error) in
	print(success) // Result state
	print(error) // Error status
})
```
When operation completed with successful status db.dat file will get to resources as update and will be used in next initialization.