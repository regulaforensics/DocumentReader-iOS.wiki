You can make some customization changes for default camera view

## Camera Frame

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

Defines the shape of document bounds border. Use one of **CameraFrameShapeType** members:
```swift
docReaderInstance.customization.cameraFrameShapeType = CameraFrameShapeType.corners
```

Defines the length (dp) of the corner side in shape mode **CameraFrameShapeType.CORNER**:
```swift
docReaderInstance.customization.cameraFrameLineLength
```
Frame is cropped by camera frame. Any changes with camera frame may alter scanning process. You can change the default camera frame view, even remove it. Discover [Functionality](https://github.com/regulaforensics/DocumentReader-iOS/wiki/Functionality#camera-frame) page to find out how to do it.

## Hint Messages

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_3_iphone8spacegrey_portrait.png)

Show/hide hint messages during video detection:
```swift
docReaderInstance.customization.showHintMessages = true/false
```

## Status Message

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/co.regula/nde/aser/creehtIMG_2_iphone8spacegrey_portrait.png)

Set a status message next to the frame:
```swift
docReaderInstance.customization.status
```

Set the text font for the status message, so-called hint message:
```swift
docReaderInstance.customization.statusTextFont
```

Hex string of main text status color:
```swift
docReaderInstance.customization.statusTextColor
```

## Result Status

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/co.regula/neaeri/a/creehtIMG_4_iphone8spacegrey_portrait.png)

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

## Animation

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_5_iphone8spacegrey_portrait.png)

If set, animation showing how to position document will be displayed. Show/hide help animation:
```swift
docReaderInstance.customization.showHelpAnimation = true/false
```

If set, expecting page turn animation will be shown. Turn on/off next page animation]:
```swift
docReaderInstance.customization.showNextPageAnimation = true/false
```

## Visual Elements

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/cloud.regula.by/index.php/apps/files_sharing/ajax/publicpreview.php?x=2880&y=772&a=true&file=IMG_6_iphone8spacegrey_portrait.png)

Hex string of visual elements color (one for all):
```swift
docReaderInstance.customization.tintColor
```

## Skip Button

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_9_iphone8spacegrey_portrait.png)

Hex string of page skipping button background:
```swift
docReaderInstanse.customization.multipageButtonBackgroundColor
```

## Loading Indicator

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_7_iphone8spacegrey_portrait.png)

Hex string of loading indicator(s) color. You can see it if you press the capture button:
```swift
docReaderInstance.customization.activityIndicatorColor
```

## Background Mask

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_8_iphone8spacegrey_portrait.png)

If set, background will be darkened around the document detection frame. Show/hide background mask:
```swift
docReaderInstance.customization.showBackgroundMask = true/false
```