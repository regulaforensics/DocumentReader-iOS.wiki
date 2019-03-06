## Camera Frame

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_1_iphone8spacegrey_portrait.png)

Set this setting to override default cropping frame on camera activity provided by scenario using one of [**DocReaderFrame**](DocReaderFrame-description) members:
```swift
docReaderInstanse.functionality.cameraFrame = DocReaderFrame.max
```
Frame is cropped by camera frame. If you set the camera frame to full screen, CORE will crop frame by phone borders. Using this setting may lead to lower performance because of huge frame size. Any changes which are connected with camera frame alter scanning process. You can also set the [camera frame width](Customization#camera-frame).

## Buttons

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-iOS/master/screenshots/IMG_10_iphone8spacegrey_portrait.png)

Show/hide torch button:
```swift
docReaderInstanse.functionality.showTorchButton = true/false
```

You can close camera view manually by using `DocumentReader.Instance().stopScanner()` function. Show/hide close button:
```swift
docReaderInstanse.functionality.showCloseButton = true/false
```

_Capture_ allows to take picture and process it as single frame. Show/hide _capture_ button:
```swift
docReaderInstanse.functionality.showCaptureButton = true/false
```

If set, frame expanding button will be shown on video capture screen. Show/hide change frame button:
```swift
docReaderInstanse.functionality.showChangeFrameButton = true/false
```

Show/hide skip next page button:
```swift
docReaderInstanse.functionality.showSkipNextPageButton = true/false
```

Show/hide the button for switching between cameras during processing:
```swift
docReaderInstanse.functionality.showCameraSwitchBtn = true/false
```


## Detection

DocumentReader will receive data from Motion Sensor and pause scanning when device is moving. Turn on/off video capture motion control:
```swift
docReaderInstanse.functionality.videoCaptureMotionControl = true/false
```

If set, scanning will be paused while camera is focusing (it can decrease camera processing speed):
```swift
docReaderInstanse.functionality.skipFocusingFrames = true/false
```

## Orientation

Defines orientation of activities by using one of [`DocReaderOrientation`](DocReaderOrientation-description) members:
```swift
docReaderInstanse.functionality.orientation = DocReaderOrientation.PORTRAIT
```

## Video settings
Set the frame resolution. Use on of [`AVCaptureSession.Preset`](https://developer.apple.com/documentation/avfoundation/avcapturesession/preset) members:
```swift
docReaderInstanse.functionality.videoSessionPreset = AVCaptureSession.Preset.hd1920x1080
```

## Skip Frames
If set, unfocused frames will be skipped:
```swift
docReaderInstanse.functionality.skipFocusingFrames = true/false
```

## Single Result
If set, the result will be displayed as soon as it is received:
```swift
docReaderInstanse.functionality.singleResult = true/false
```

## Camera Session
If set, camera session will be paused as soon as the result is received:
```swift
docReaderInstanse.functionality.cameraSessionIsPaused = true/false
```

## Back or Front camera
You can set [`AVCaptureDevice.Position`](https://developer.apple.com/documentation/avfoundation/avcapturedevice/position) for video session:
```swift
docReaderInstanse.functionality.cameraPosition = AVCaptureDevice.Position.back
```