# `extends` [`StatefulWidget`](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)

* [`InfobipRTCVideoView(String streamId)`](#constructor)
\
\
* [`String streamId`](#streamId)
\
\
<a name="constructor"></a>

## `InfobipRTCVideoView(streamId)`

### Description

Creates a new instance of `InfobipRTCVideoView`, which hold ID of the stream being shown through this view.

### Arguments

* `streamId`: [`String`](https://api.dart.dev/stable/2.15.1/dart-core/String-class.html) - ID of the stream that this video view will be showing.

### Returns

* `none`

### Example

```javascript
let videoView = InfobipRTCVideoView("local");
```

\
\
<a name="streamId"></a>

## `streamId`

### Description

Represents ID of the stream that this video view will be showing.

### Type

[`String`](https://api.dart.dev/stable/2.15.1/dart-core/String-class.html) - Stream ID.

### Example

```dart
let videoView = InfobipRTCVideoView("local");
Fluttertoast.showToast(
        msg: videoView.streamId,
        toastLength: Toast.LENGTH_SHORT,
        gravity: ToastGravity.CENTER,
        timeInSecForIosWeb: 1,
        backgroundColor: Colors.white,
        textColor: Colors.black,
        fontSize: 16.0
    );
```
