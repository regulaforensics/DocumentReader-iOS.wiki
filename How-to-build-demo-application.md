You can find sources of demo application [here](https://github.com/regulaforensics/DocumentReader-iOS). You could easily use framework in both languages Swift or Objective C.
1.  Download or clone current repository using command  `git clone https://github.com/regulaforensics/DocumentReader-iOS.git`.
2.  Download and install latest  [Xcode](https://developer.apple.com/xcode/download).
3. Get trial license for demo application at  [licensing.regulaforensics.com](https://licensing.regulaforensics.com/)  (`regula.license`  file).
4. Select and download appropriate database version on "Databases" page (`db.dat` file). Add `db.dat` file to project.
5.  Copy  `regula.license`  file to  `Samples/DocumentReaderSwift-sample/DocumentReaderSwift-sample`  folder for Swift example or  `Samples/DocumentReaderObjectiveC-sample/DocumentReaderObjectiveC-sample`  folder for Objective C example.
6.  Open workspace  `Samples/DocumentReaderSwift-sample/DocumentReaderSwift-sample.xcworkspace`  in Xcode or  `Samples/DocumentReaderObjectiveC-sample/DocumentReaderObjectiveC-sample.xcworkspace`  for Objective C example.
7.  Change bundle ID to specified during registration of your license key at  [licensing.regulaforensics.com](https://licensing.regulaforensics.com/)(`regula.DocumentReader`  by default).
8.  Select target  `Pod install`  and run it. Optionally you may install pods manually by running  `pod install`  in  `Samples/DocumentReaderSwift-sample`  directory