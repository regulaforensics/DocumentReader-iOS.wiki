You can find sources of demo application [here](https://github.com/regulaforensics/DocumentReader-iOS). You could easily use framework in both languages Swift or Objective C.
1. Get trial license for demo application at [licensing.regulaforensics.com](https://licensing.regulaforensics.com/)(`regula.license` file) with specific bundle ID which will used into app.
2. Download or clone repository using command `git clone https://github.com/regulaforensics/DocumentReader-iOS.git`.
3. Download and install latest [Xcode](https://developer.apple.com/xcode/download).
4. Copy file `regula.license` to `Samples/DocumentReaderSwift-sample/DocumentReaderSwift-sample` for Swift example or `Samples/DocumentReaderObjectiveC-sample/DocumentReaderObjectiveC-sample` for Objective C.
5. Open workspace using Xcode `Samples/DocumentReaderSwift-sample/DocumentReaderSwift-sample.xcworkspace` for Swift example or `Samples/DocumentReaderObjectiveC-sample/DocumentReaderObjectiveC-sample.xcworkspace` for Objective C.
6. Change bundle ID to specified during registration of your license key at [licensing.regulaforensics.com](https://licensing.regulaforensics.com/), see point 1 (`regula.DocumentReader` by default).
7. Select target `Pod install` and run it. Optionally you may install pods manually by running `pod install` in `Samples/DocumentReaderSwift-sample` or `Samples/DocumentReaderObjectiveC-sample` directory from terminal.
