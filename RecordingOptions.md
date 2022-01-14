* [`RecordingOptions(audio: bool audio, video: bool video)`](#constructor)
\
\
* [`bool audio`](#audio)
* [`bool video`](#video)
\
\
<a name="constructor"></a>

## `RecordingOptions(audio: audio, video: video)`

### Description

Creates a new instance of `RecordingOptions`, which holds information if the audio and video will be recorded during the call. Uses named parameters.

### Arguments

* `audio`: [`bool`](https://api.dart.dev/stable/2.15.1/dart-core/bool-class.html) - Defines if the audio will be recorded during the call. If set to true, the audio will be recorded for this call, otherwise it will not.
* `video`: [`bool`](https://api.dart.dev/stable/2.15.1/dart-core/bool-class.html) - Defines if the video will be recorded during the call. If set to true, the video will be recorded for this call, otherwise it will not.

### Returns

* `none`

### Example

```javascript
let recordingOptions = RecordingOptions(audio: true, video: true);
```

\
\
<a name="audio"></a>

## `audio`

### Description

Defines if the audio will be recorded during the call. If set to true, the audio will be recorded for this call, otherwise it will not.

### Type

[`bool`](https://api.dart.dev/stable/2.15.1/dart-core/bool-class.html)

### Example

```dart
let recordingOptions = RecordingOptions(audio: true, video: true);
let callOptions = CallOptions(video: true, recordingOptions: recordingOptions);
Fluttertoast.showToast(
        msg: "Audio is currently " + (recordingOptions.audio ? "being recorded" : "not being recorded"),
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
<a name="video"></a>

## `video`

### Description

Defines if the video will be recorded during the call. If set to true, the video will be recorded for this call, otherwise it will not.

### Type

[`bool`](https://api.dart.dev/stable/2.15.1/dart-core/bool-class.html)

### Example

```dart
let recordingOptions = RecordingOptions(audio: true, video: true);
let callOptions = CallOptions(video: true, recordingOptions: recordingOptions);
Fluttertoast.showToast(
        msg: "Video is currently " + (recordingOptions.video ? "being recorded" : "not being recorded"),
        toastLength: Toast.LENGTH_SHORT,
        gravity: ToastGravity.CENTER,
        timeInSecForIosWeb: 1,
        backgroundColor: Colors.white,
        textColor: Colors.black,
        fontSize: 16.0
    );
```
