* [`VideoOptions(cameraOrientation: CameraOrientation cameraOrientation)`](#constructor)
\
\
* [`CameraOrientation cameraOrientation`](#cameraOrientation)
\
\
<a name="constructor"></a>

## `VideoOptions(cameraOrientation: cameraOrientation)`

### Description

Creates a new instance of `VideoOptions`, which holds information about the video being streamed during the call, like which camera is going to be used on mobile devices (front or back). Uses named parameters.

### Arguments

* `cameraOrientation`: [`CameraOrientation`](./CameraOrientation) - Sets which camera will be used on mobile devices (front or back).

### Returns

* `none`

### Example

```javascript
let videoOptions = VideoOptions(cameraOrientation: CameraOrientation.front);
```

\
\
<a name="cameraOrientation"></a>

## `cameraOrientation`

### Description

Defines if the front or back camera is going to be used on mobile devices.

### Type

[`CameraOrientation`](./CameraOrientation)

### Example

```dart
let videoOptions = VideoOptions(cameraOrientation: CameraOrientation.front);
Fluttertoast.showToast(
        msg: "Video is currently using " + (videoOptions.cameraOrientation == CameraOrientation.front ? "front camera" : "back camera"),
        toastLength: Toast.LENGTH_SHORT,
        gravity: ToastGravity.CENTER,
        timeInSecForIosWeb: 1,
        backgroundColor: Colors.white,
        textColor: Colors.black,
        fontSize: 16.0
    );
```
