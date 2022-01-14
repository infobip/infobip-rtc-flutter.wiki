* [`Future<OutgoingCall> call(CallRequest callRequest, [CallOptions callOptions])`](#call)
* [`Future<OutgoingCall> callPhoneNumber(CallRequest callRequest)`](#callPhoneNumber)
* [`Future<OutgoingCall> callConversations(CallConversationsRequest callRequest, [CallOptions callOptions])`](#callConversations)
\
\
<a name="call"></a>

## `call(callRequest, [callOptions])`

### Description

Makes an outgoing call to another user of Infobip's WebRTC platform.

### Arguments

* `callRequest`: [`CallRequest`](./CallRequest) - Object containing all information needed to make an outgoing call.
* `callOptions`: [`CallOptions`](./CallOptions) - Optional argument containing options for the call, like if the video should be enabled, [`RecordingOptions`](./RecordingOptions), and [`VideoOptions`](./VideoOptions).

### Returns

* [`OutgoingCall`](./OutgoingCall) - Instance of the `OutgoingCall`.

### Example

* Audio call

```dart
let callRequest = CallRequest(token, identity, callEventListener);
let outgoingCall = await InfobipRTC.call(callRequest);
```

* Call with video enabled

```dart
let callRequest = CallRequest(token, identity, callEventListener);
let callOptions = CallOptions(video: true);
let outgoingCall = await InfobipRTC.call(callRequest, callOptions);
```

* Call with video and recording for audio and video enabled

```dart
let callRequest = CallRequest(token, identity, callEventListener);
let callOptions = CallOptions(video: true, 
                              recordingOptions: RecordingOptions(
                                  audio: true,
                                  video: true
                                ));
let outgoingCall = await InfobipRTC.call(callRequest, callOptions);
```

\
\
<a name="callPhoneNumber"></a>

## `callPhoneNumber(callRequest)`

### Description

Makes an outgoing call to a given phone number (physical device, connected to Public Switched Telephone Network, mobile
or landline).

### Arguments

* `callRequest`: [`CallRequest`](./CallRequest) - Object containing all information needed to make an outgoing call.

### Returns

* [`OutgoingCall`](./OutgoingCall) - Instance of the `OutgoingCall`.

### Example

```dart
let callRequest = CallRequest(token, identity, callEventListener);
let outgoingCall = await InfobipRTC.callPhoneNumber(callRequest);
```

\
\
<a name="callConversations"></a>

## `callConversations(callConversationsRequest, [callOptions])`

### Description

Makes an outgoing call to Infobip Conversations platform.

### Arguments

* `callConversationsRequest`: [`CallConversationsRequest`](./CallConversationsRequest) - Object containing all
  information needed to make an outgoing call.
* `callOptions`: [`CallOptions`](./CallOptions) - Optional argument containing options for the call, like if the video should be enabled, [`RecordingOptions`](./RecordingOptions), and [`VideoOptions`](./VideoOptions).

### Returns

* [`OutgoingCall`](./OutgoingCall) - Instance of the `OutgoingCall`.

### Example

* Audio call to the Conversations platform

```dart
let callConversationsRequest = CallConversationsRequest(token, callEventListener);
let outgoingCall = await InfobipRTC.callConversations(callConversationsRequest);
```

* Call with video enabled

```dart
let callConversationsRequest = CallConversationsRequest(token, callEventListener);
let callOptions = CallOptions(video: true);
let outgoingCall = await InfobipRTC.callConversations(callConversationsRequest, callOptions);
```

* Call with video and recording for audio and video enabled

```dart
let callConversationsRequest = CallConversationsRequest(token, callEventListener);
let callOptions = CallOptions(video: true, 
                              recordingOptions: RecordingOptions(
                                  audio: true,
                                  video: true
                                ));
let outgoingCall = await InfobipRTC.callConversations(callConversationsRequest, callOptions);
```
