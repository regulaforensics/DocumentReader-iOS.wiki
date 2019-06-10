# Content
* [Process Params](#process-params)
  * [Multipage Processing](#multipage-processing)
  * [Date Format](#date-format)
  * [Logs](#logs)
  * [Scenario](#scenario)
  * [Barcode Types](#barcode-types)
  * [Filters](#filters)
  * [Detection](#detection)
* [Functionality](#functionality)
  * [Camera Frame](#camera-frame)
  * [Buttons](#buttons)
  * [Detection](#detection-1)
  * [Orientation](#orientation)
  * [Video Settings](#video-settings)
  * [Single Result](#single-result)
  * [Back or Front camera](#back-or-front-camera)
* [Customization](#customization)
  * [Camera Frame](#camera-frame-1)
  * [Status Message](#status-message)
  * [Result Status Message](#result-status-message)
  * [Animation](#animation)
  * [Visual Elements](#visual-elements)
  * [Skip Button](#skip-button)
  * [Loading Indicator](#loading-indicator)
  * [Background](#background)
* [Version](#version)
* [Other](#other)
  * [Camera Session](#camera-session)

## Process Params
### Multipage Processing

Multipage processing allows to read more than one page. Turn on/off multipage:
```swift
docReaderInstance.processParams.multipageProcessing = true/false
```

### Date Format

You can change the format string of displayed dates in the results. Mask examples: "dd/mm/yyyy", "mm/dd/yyyy", "dd-mm-yyyy", "mm-dd-yyyy", "dd/mm/yy":
```swift
docReaderInstance.processParams.dateFormat = "dd-mm-yyyy"
```

### Logs

If set, CORE logs will be written to the console:
```swift
docReaderInstance.processParams.logs = true/false
```

If set, input images will be saved (in case of reading problems). Turn on/off images saving:
```swift
docReaderInstance.processParams.debugSaveImages = true/false
```

If set, input images will be cropped and saved. Turn on/off image saving:
```swift
docReaderInstance.processParams.debugSaveCroppedImages = true/false
```

If set, deep logs will be saved (in case of reading problems). Turn on/off logs saving:
```swift
docReaderInstance.processParams.debugSaveLogs = true/false
```

Allows you to get the path to the folder of the current session. Before using this, enable save logs. Each new session provides different path:
```swift
docReaderInstance.processParams.sessionLogFolder
```

### Scenario

Set proper scenario. You can find information of how to get available scenarios [here](Available-Scenarios):
```swift
docReaderInstance.processParams.scenario = "Barcode"
```

### Barcode Types
Set the types of [barcodes](BarcodeType-description) that you wish to process:
```swift
docReaderInstance.processParams.barcodeTypes = [BarcodeType.Aztec.rawValue, BarcodeType.QR.rawValue]
```

### Filters
Set the [list of the document ID's](https://downloads.regulaforensics.com/work/SDK/doc/AllDocs/Documents%20List.xls) to process. All documents will be processed, if empty:
```swift
docReaderInstance.processParams.documentIDList = [-274257313, -2004898043]
```

If you read document which contains MRZ, all fields will be extracted. If you read document with OCR, you can set the list of [field types](FieldType-description) that you wish to extract, other fields will be skipped during processing.  All fields will be extracted, if the _fieldTypesFilter_ is empty:
```swift
docReaderInstance.processParams.fieldTypesFilter = [FieldType.ft_Date_of_Expiry.rawValue]
```

### Detection
If you enable this parameter, document focus check will be omitted:
```swift
docReaderInstance.processParams.disableFocusingCheck = true/false
```

## Functionality
### Camera Frame

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_1_iphone8spacegrey_portrait.png)

Set this setting to override default cropping frame on camera activity provided by scenario using one of [**DocReaderFrame**](DocReaderFrame-description) members:
```swift
docReaderInstance.functionality.cameraFrame = DocReaderFrame.max
```
Frame is cropped by camera frame. If you set the camera frame to full screen, CORE will crop frame by phone borders. Using this setting may lead to lower performance because of huge frame size. Any changes which are connected with camera frame alter scanning process. You can also set the [camera frame width](#camera-frame-1).

### Buttons

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_10_iphone8spacegrey_portrait.png)

Show/hide torch button:
```swift
docReaderInstance.functionality.showTorchButton = true/false
```

You can close camera view manually by using `docReaderInstance.stopScanner()` function. Show/hide close button:
```swift
docReaderInstance.functionality.showCloseButton = true/false
```

_Capture_ allows to take picture and process it as single frame. Show/hide _capture_ button:
```swift
docReaderInstance.functionality.showCaptureButton = true/false
```

If set, frame expanding button will be shown on video capture screen. Show/hide change frame button:
```swift
docReaderInstance.functionality.showChangeFrameButton = true/false
```

Show/hide skip next page button:
```swift
docReaderInstance.functionality.showSkipNextPageButton = true/false
```

Show/hide the button for switching between cameras during processing:
```swift
docReaderInstance.functionality.showCameraSwitchBtn = true/false
```


### Detection

DocumentReader will receive data from Motion Sensor and pause scanning when device is moving. Turn on/off video capture motion control:
```swift
docReaderInstance.functionality.videoCaptureMotionControl = true/false
```

If set, scanning will be paused while camera is focusing (it can decrease camera processing speed):
```swift
docReaderInstance.functionality.skipFocusingFrames = true/false
```

### Orientation

Defines orientation of activities by using one of [`DocReaderOrientation`](DocReaderOrientation-description) members:
```swift
docReaderInstance.functionality.orientation = DocReaderOrientation.PORTRAIT
```

**Note**: Make sure that selected orientation corresponds to your application’s orientation. Otherwise, it may lead to unexpected behaviour.

### Video settings
Set the frame resolution. Use on of [`AVCaptureSession.Preset`](https://developer.apple.com/documentation/avfoundation/avcapturesession/preset) members:
```swift
docReaderInstance.functionality.videoSessionPreset = AVCaptureSession.Preset.hd1920x1080
```

### Single Result
If set, the result will be displayed as soon as it is received:
```swift
docReaderInstance.functionality.singleResult = true/false
```

### Back or Front camera
You can set [`AVCaptureDevice.Position`](https://developer.apple.com/documentation/avfoundation/avcapturedevice/position) for video session:
```swift
docReaderInstance.functionality.cameraPosition = AVCaptureDevice.Position.back
```

## Customization
### Camera Frame

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_1_iphone8spacegrey_portrait.png)

Set thickness of document bounds border on the video preview (dp):
```swift
docReaderInstance.customization.cameraFrameBorderWidth
```

Hex string of document bounds border color in default state:
```swift
docReaderInstance.customization.cameraFrameDefaultColor
```

Hex string of document bounds border color in document detected state:
```swift
docReaderInstance.customization.cameraFrameActiveColor
```

Defines the shape of document bounds border. Use one of [`CameraFrameShapeType`](CameraFrameShapeType-description) members:
```swift
docReaderInstance.customization.cameraFrameShapeType = CameraFrameShapeType.corners
```

Defines the length (dp) of the corner side in shape mode **CameraFrameShapeType.corners**:
```swift
docReaderInstance.customization.cameraFrameLineLength
```
Frame is cropped by camera frame. Any changes with camera frame may alter scanning process. You can change the default camera frame view, even remove it. Discover [Functionality](#camera-frame) page to find out how to do it.

### Status Message

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_2_iphone8spacegrey_portrait.png)

Set a status message next to the frame:
```swift
docReaderInstance.customization.status
```

Turn on/off status message:
```swift
docReaderInstance.customization.showStatusMessages = true/false
```

Set the text font for the status message, so-called hint message:
```swift
docReaderInstance.customization.statusTextFont
```

Hex string of main text status color:
```swift
docReaderInstance.customization.statusTextColor
```

Allows you to change the location of the status. For example, if you set the multiplier to 0.5 and the number of pixels by vertical is equal to 800, your message will be centralized and located at 200 px from top, i.e. (800 / 2) * 0.5 = 200 px. If multiplier is equal to 1, the message will be centered. If multiplier is equal to zero, default location will be used:
```swift
docReaderInstance.customization.statusPositionMultiplier = 0.5
```

### Result Status Message

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_4_iphone8spacegrey_portrait.png)

Turn on/off result status message:
```swift
docReaderInstance.customization.showResultStatusMessages = true/false
```

Set the text font for the current status:
```swift
docReaderInstance.customization.resultStatusTextFont
```

Hex string of current text status color:
```swift
docReaderInstance.customization.resultStatusTextColor
```

Hex string of current text status background color:
```swift
docReaderInstance.customization.resultStatusBackgroundColor
```

Allows you to change the location of the results status. For example, if you set the multiplier to 0.5 and the number of pixels by vertical is equal to 800, your message will be centralized and located at 200 px from top, i.e. (800 / 2) * 0.5 = 200 px. If multiplier is equal to 1, the message will be centered. If multiplier is equal to zero, default location will be used:
```java
docReaderInstance.customization.resultStatusPositionMultiplier = 0.5
```

### Animation

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_5_iphone8spacegrey_portrait.png)

If set, animation showing how to position document will be displayed. Show/hide help animation:
```swift
docReaderInstance.customization.showHelpAnimation = true/false
```

If set, expecting page turn animation will be shown. Turn on/off next page animation]:
```swift
docReaderInstance.customization.showNextPageAnimation = true/false
```

You can set image for help animation. If not set, default image will be used:
```swift
docReaderInstance.customization.helpAnimationImage = icon
```

You can set front image for multipage animation. If not set, default image will be used:
```swift
docReaderInstance.customization.multipageAnimationFrontImage = icon
```

You can set back image for multipage animation. If not set, default image will be used:
```swift
docReaderInstance.customization.multipageAnimationBackImage = icon
```

### Visual Elements

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_6_iphone8spacegrey_portrait.png)

Hex string of visual elements color (one for all):
```swift
docReaderInstance.customization.tintColor
```

### Skip Button

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_9_iphone8spacegrey_portrait.png)

Hex string of page skipping button background:
```swift
docReaderInstance.customization.multipageButtonBackgroundColor
```

### Loading Indicator

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_7_iphone8spacegrey_portrait.png)

Hex string of loading indicator(s) color. You can see it if you press the capture button:
```swift
docReaderInstance.customization.activityIndicatorColor
```

### Background

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_8_iphone8spacegrey_portrait.png)

If set, background will be darkened around the document detection frame. Show/hide background mask:
```swift
docReaderInstance.customization.showBackgroundMask = true/false
```

Allows to set image within [camera frame](Customization#camera-frame):
```swift
docReaderInstance.customization.borderBackgroundImage = icon
```

## Version
To get the API version use:
```swift
docReaderInstance.version.api
```

To get the CORE version use:
```swift
docReaderInstance.version.core
```

To get the CORE mode use:
```swift
docReaderInstance.version.coreMode
```


Allows you to get database id, e.g. KAZ:
```swift
docReaderInstance.version.database.databaseID
```

To get the database version use:
```swift
docReaderInstance.version.database.version
```

Allows you to get the database export date:
```swift
docReaderInstance.version.database.date
```

To get the list of supported database documents use:
```swift
docReaderInstance.version.database.databaseDescription
```

Allows to get the number of supported database countries:
```swift
docReaderInstance.version.database.countriesNumber
```

Allows to get the number of supported database documents:
```swift
docReaderInstance.version.database.documentsNumber
```

## Other
### Camera Session
If set, camera session will be paused as soon as the result is received:
```swift
docReaderInstance.cameraSessionIsPaused = true/false
```