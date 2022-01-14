* [`CallOptions(video: bool video, recordingOptions: RecordingOptions recordingOptions, videoOptions: VideoOptions videoOptions, customData: Map<String, String> customData)`](#constructor)
\
\
* [`bool video`](#video)
* [`RecordingOptions recordingOptions`](#recordingOptions)
* [`VideoOptions videoOptions`](#videoOptions)
* [`Map<String, String> customData`](#customData)
\
\
<a name="constructor"></a>

## `CallOptions(video: video, recordingOptions: recordingOptions, videoOptions: videoOptions, customData: customData)`

### Description

Creates a new instance of `CallOptions`, which holds information about the call being initiated. Uses named parameters.

### Arguments

* `video`: [`bool`](https://api.dart.dev/stable/2.15.1/dart-core/bool-class.html) - Defines if the user will start the call with video enabled. If set to true, the video is enabled for this call, otherwise it is disabled.
* `recordingOptions`: [`RecordingOptions`](./RecordingOptions) - Holds information if the audio and video will be recorded during the call.
* `videoOptions`: [`VideoOptions`](./VideoOptions) - Holds information about the video being streamed during the call, like which camera is going to be used on mobile devices (front or back).
* `customData`: [`Map<String, String>`](https://api.dart.dev/stable/2.15.1/dart-core/Map-class.html) - Map for custom data that can be sent through call to destination.

### Returns

* `none`

### Example

```javascript
let callOptions = CallOptions(
                video: true,
                recordingOptions:
                    RecordingOptions(audio: true, video: true),
                videoOptions: VideoOptions(
                    cameraOrientation: CameraOrientation.front)))));
```

\
\
<a name="video"></a>

## `video`

### Description

Defines if the user will start the call with video enabled. If set to true, the video is enabled for this call, otherwise it is disabled.

### Type

[`bool`](https://api.dart.dev/stable/2.15.1/dart-core/bool-class.html)

### Example

```dart
let callOptions = CallOptions(video: true);
Fluttertoast.showToast(
        msg: "Video is currently " + (callOptions.video ? "on" : "off"),
        toastLength: Toast.LENGTH_SHORT,
        gravity: ToastGravity.CENTER,
        timeInSecForIosWeb: 1,
        backgroundColor: Colors.white,
        textColor: Colors.black,
        fontSize: 16.0
    );
```

\
\
<a name="recordingOptions"></a>

## `recordingOptions`

### Description

Holds information if the audio and video will be recorded during the call.

### Type

[`RecordingOptions`](./RecordingOptions)

### Example

```dart
let callOptions = CallOptions(video: true, 
                              recordingOptions: RecordingOptions(
                                  audio: true,
                                  video: true
                                ));
Fluttertoast.showToast(
        msg: callOptions.recordingOptions,
        toastLength: Toast.LENGTH_SHORT,
        gravity: ToastGravity.CENTER,
        timeInSecForIosWeb: 1,
        backgroundColor: Colors.white,
        textColor: Colors.black,
        fontSize: 16.0
    );
```

\
\
<a name="videoOptions"></a>

## `videoOptions`

### Description

Holds information about the video being streamed during the call, like which camera is going to be used on mobile devices (front or back).

### Type

[`VideoOptions`](./VideoOptions)

### Example

```dart
let callOptions = CallOptions(video: true, 
                              videoOptions: VideoOptions(
                                  cameraOrientation: CameraOrientation.front
                                ));
Fluttertoast.showToast(
        msg: callOptions.videoOptions,
        toastLength: Toast.LENGTH_SHORT,
        gravity: ToastGravity.CENTER,
        timeInSecForIosWeb: 1,
        backgroundColor: Colors.white,
        textColor: Colors.black,
        fontSize: 16.0
    );
```

\
\
<a name="customData"></a>

## `customData`

### Description

Map for custom data that can be sent through call to destination.

### Type

* [`Map<String, String>`](https://api.dart.dev/stable/2.15.1/dart-core/Map-class.html) - Value of custom data representing the additional custom information sent with the initiated call.
