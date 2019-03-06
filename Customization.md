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

Defines the shape of document bounds border. Use one of [`CameraFrameShapeType`](CameraFrameShapeType-description) members:
```swift
docReaderInstance.customization.cameraFrameShapeType = CameraFrameShapeType.corners
```

Defines the length (dp) of the corner side in shape mode **CameraFrameShapeType.corners**:
```swift
docReaderInstance.customization.cameraFrameLineLength
```
Frame is cropped by camera frame. Any changes with camera frame may alter scanning process. You can change the default camera frame view, even remove it. Discover [Functionality](Functionality#camera-frame) page to find out how to do it.

## Status Message

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_2_iphone8spacegrey_portrait.png)

Set a status message next to the frame:
```swift
docReaderInstance.customization.status
```

Turn on/off status message:
```swift
docReaderInstanse.customization.showStatusMessages = true/false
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
docReaderInstanse.customization.statusPositionMultiplier = 0.5
```

## Result Status Message

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_4_iphone8spacegrey_portrait.png)

Turn on/off result status message:
```swift
docReaderInstanse.customization.showResultStatusMessages = true/false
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
docReaderInstanse.customization.resultStatusPositionMultiplier = 0.5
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

You can set image for help animation. If not set, default image will be used:
```swift
docReaderInstanse.customization.helpAnimationImage = icon
```

You can set front image for multipage animation. If not set, default image will be used:
```swift
docReaderInstanse.customization.multipageAnimationFrontImage = icon
```

You can set back image for multipage animation. If not set, default image will be used:
```swift
docReaderInstanse.customization.multipageAnimationBackImage = icon
```

## Visual Elements

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_6_iphone8spacegrey_portrait.png)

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

## Background

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_8_iphone8spacegrey_portrait.png)

If set, background will be darkened around the document detection frame. Show/hide background mask:
```swift
docReaderInstance.customization.showBackgroundMask = true/false
```

Allows to set image within [camera frame](Customization#camera-frame):
```swift
docReaderInstanse.customization.borderBackgroundImage = icon
```