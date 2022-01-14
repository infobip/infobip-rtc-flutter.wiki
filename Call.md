## Attributes

* [`String id`](#id)
* [`String correlationId`](#correlationId)
* [`CallOptions callOptions`](#callOptions)
* [`CallStatus status`](#status)
* [`bool muted`](#muted)
* [`bool speakerphone`](#speakerphone)
* [`int duration`](#duration)
* [`Date startTime`](#startTime)
* [`Date endTime`](#endTime)
* [`Date establishTime`](#establishTime)
* [`bool hasLocalVideo`](#hasLocalVideo)
* [`bool hasRemoteVideo`](#hasRemoteVideo)
* [`bool hasScreenShare`](#hasScreenShare)
* [`CameraOrientation cameraOrientation`](#cameraOrientation)
* [`User source`](#source)
* [`User destination`](#destination)

## Methods

* [`Future<void> mute(bool mute)`](#mute)
* [`Future<void> setSpeakerphone(bool enabled)`](#setSpeakerphone)
* [`Future<void> localVideo(bool localVideo)`](#localVideo)
* [`Future<void> setCameraOrientation(CameraOrientation orientation)`](#setCameraOrientation)
* [`Future<void> hangup()`](#hangup)
\
\
<a name="id"></a>

## `id`

### Description

Represents ID of a call, unique identifier for every call on Infobip RTC platform.

### Type

[`String`](https://api.dart.dev/stable/2.15.1/dart-core/String-class.html) - Call ID.

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);
Fluttertoast.showToast(
        msg: outgoingCall.id,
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
<a name="correlationId"></a>

## `correlationId`

### Description

Represents unique conversation identifier shared for every call leg included in single conversation.

### Type

[`String`](https://api.dart.dev/stable/2.15.1/dart-core/String-class.html) - Correlation ID.

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);
Fluttertoast.showToast(
        msg: outgoingCall.correlationId,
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
<a name="callOptions"></a>

## `callOptions`

### Description

Represents call options used to construct a call.

### Type

[`CallOptions`](./CallOptions) - Call options.

### Example

```dart
let callRequest = CallRequest(token, destination);
let callOptions = CallOptions(video: true);
let outgoingCall = await InfobipRTC.call(callRequest, callOptions);
Fluttertoast.showToast(
        msg: outgoingCall.callOptions,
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
<a name="status"></a>

## `status`

### Description

Represents current call status.

### Type

[`CallStatus`](./CallStatus) - Call status.

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);
Fluttertoast.showToast(
        msg: outgoingCall.status,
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
<a name="muted"></a>

## `muted`

### Description

Represents information whether audio is muted or not.

### Type

[`bool`](https://api.dart.dev/stable/2.15.1/dart-core/bool-class.html) - Is audio muted

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);
Fluttertoast.showToast(
        msg: outgoingCall.muted ? "Call is muted" : "Call is not muted",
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
<a name="speakerphone"></a>

## `speakerphone`

### Description

Represents information whether speakerphone is enabled or not.

### Type

[`bool`](https://api.dart.dev/stable/2.15.1/dart-core/bool-class.html) - Is speakerphone on

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);
Fluttertoast.showToast(
        msg: outgoingCall.speakerphone ? "Speakerphone is on" : "Speakerphone is off",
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
<a name="duration"></a>

## `duration`

### Description

Represents call duration in seconds calculated from the time call was established. Initially, duration is `0`.

### Type

[`int`](https://api.dart.dev/stable/2.15.1/dart-core/int-class.html) - Call duration

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);
@override
void onHangup(CallHangupEvent callHangupEvent) {
    let durationInSeconds = call.duration();
    let seconds = ('0' + Math.floor(durationInSeconds % 60)).slice(-2);
    let minutes = ('0' + (Math.floor(durationInSeconds / 60) % 60)).slice(-2);
    let hours = ('0' + Math.floor(durationInSeconds / 3600)).slice(-2);
    Fluttertoast.showToast(
        msg: hours + ":" + minutes + ":" + seconds,
        toastLength: Toast.LENGTH_SHORT,
        gravity: ToastGravity.CENTER,
        timeInSecForIosWeb: 1,
        backgroundColor: Colors.white,
        textColor: Colors.black,
        fontSize: 16.0
    );
}

```

\
\
<a name="startTime"></a>

## `startTime`

### Description

Represents time when the call started (but not yet established).

### Type

[`DateTime`](https://api.dart.dev/stable/2.15.1/dart-core/DateTime-class.html) - Time when the call started

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);
Fluttertoast.showToast(
        msg: outgoingCall.startTime,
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
<a name="endTime"></a>

## `endTime`

### Description

Represents time when the call finished. Initially, endTime is `null`.

### Type

[`DateTime`](https://api.dart.dev/stable/2.15.1/dart-core/DateTime-class.html) - Time when the call finished

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);

@override
void onHangup(CallHangupEvent callHangupEvent) {
    Fluttertoast.showToast(
        msg: outgoingCall.endTime,
        toastLength: Toast.LENGTH_SHORT,
        gravity: ToastGravity.CENTER,
        timeInSecForIosWeb: 1,
        backgroundColor: Colors.white,
        textColor: Colors.black,
        fontSize: 16.0
    );
}
```

\
\
<a name="establishTime"></a>

## `establishTime`

### Description

Represents time when the call was established. Initially, establishTime is `null`.

### Type

[`DateTime`](https://api.dart.dev/stable/2.15.1/dart-core/DateTime-class.html) - Time when the call was established

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);

@override
void onEstablished(CallEstablishedEvent callEstablishedEvent) {
    Fluttertoast.showToast(
        msg: outgoingCall.establishTime,
        toastLength: Toast.LENGTH_SHORT,
        gravity: ToastGravity.CENTER,
        timeInSecForIosWeb: 1,
        backgroundColor: Colors.white,
        textColor: Colors.black,
        fontSize: 16.0
    );
}
```

\
\
<a name="hasLocalVideo"></a>

## `hasLocalVideo`

### Description

Represents information whether the current call has local video or not.

### Type

[`bool`](https://api.dart.dev/stable/2.15.1/dart-core/bool-class.html) - Call has local video

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);
Fluttertoast.showToast(
        msg: outgoingCall.hasLocalVideo,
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
<a name="cameraOrientation"></a>

## `cameraOrientation`

### Description

Represents current camera orientation.

### Type

[`CameraOrientation`](./CameraOrientation) - Camera orientation.

### Example

```dart
let callRequest = CallRequest(token, destination);
let callOptions = CallOptions(video: true, 
                              videoOptions: VideoOptions(
                                  cameraOrientation: CameraOrientation.front
                                ));
let outgoingCall = await InfobipRTC.call(callRequest, callOptions);
Fluttertoast.showToast(
        msg: "Current camera orientation is " + outgoingCall.cameraOrientation,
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
<a name="source"></a>

## `source`

### Description

Represents User from whom the call originated.

### Type

[`User`](./User) - User from whom the call originated.

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);
Fluttertoast.showToast(
        msg: "Got call from user " + outgoingCall.source.identity,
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
<a name="destination"></a>

## `destination`

### Description

Represents destination User which was called.

### Type

[`User`](./User) - Destination to which call was placed.

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);
Fluttertoast.showToast(
        msg: "Called user " + outgoingCall.destination.identity,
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
<a name="mute"></a>

## `mute(bool mute)`

### Description

Mutes and unmutes the microphone for the local user.

### Arguments

* `mute`: [`bool`](https://api.dart.dev/stable/2.15.1/dart-core/bool-class.html) - Defines whether call should be muted after action or not.

### Returns

none

### Example

```dart
let callRequest = CallRequest(token, identity, callEventListener);
let outgoingCall = await InfobipRTC.call(callRequest);
outgoingCall.mute(true); // mutes the call
```

\
\
<a name="setSpeakerphone"></a>

## `setSpeakerphone(bool enabled)`

### Description

Toggles whether sound should be played on the speakerphone or not. When call is started, it is disabled by default.

### Arguments

* `enabled`: [`bool`](https://api.dart.dev/stable/2.15.1/dart-core/bool-class.html) - Defines whether sound should be played on the speakerphone or not.

### Returns

none

### Example

```dart
let callRequest = CallRequest(token, identity, callEventListener);
let outgoingCall = await InfobipRTC.call(callRequest);
outgoingCall.setSpeakerphone(true); // enables the speakerphone
```

\
\
<a name="localVideo"></a>

## `localVideo(bool localVideo)`

### Description

Toggles whether local video should be enabled or not. For video calls it is enabled by default.

### Arguments

* `localVideo`: [`bool`](https://api.dart.dev/stable/2.15.1/dart-core/bool-class.html) - Defines whether local video should be enabled or not.

### Returns

none

### Example

```dart
let callRequest = CallRequest(token, identity, callEventListener);
let callOptions = CallOptions(video: true);
let outgoingCall = await InfobipRTC.call(callRequest, callOptions);
outgoingCall.localVideo(false); // turns off the local video
```

\
\
<a name="setCameraOrientation"></a>

## `setCameraOrientation(CameraOrientation orientation)`

### Description

Represents current camera orientation.

### Arguments

* `orientation`: [`CameraOrientation`](./CameraOrientation) - Defines if the front or back camera is used.

### Returns

none

### Example

```dart
let callRequest = CallRequest(token, identity, callEventListener);
let outgoingCall = await InfobipRTC.call(callRequest);
outgoingCall.setCameraOrientation(CameraOrientation.back); // uses back camera for video
```

\
\
<a name="hangup"></a>

## `hangup()`

### Description

Terminates the call and sends both users a hangup event.

### Arguments

none

### Returns

none

### Example

```dart
let callRequest = CallRequest(token, identity, callEventListener);
let outgoingCall = await InfobipRTC.call(callRequest);
outgoingCall.hangup(); // hangs up the call
```
