* [`String identity`](#identity)
* [`String displayName`](#displayName)
\
\
<a name="identity"></a>

## `identity`

### Description

Identifier for the user on our Infobip platform.

### Type

[`String`](https://api.dart.dev/stable/2.15.1/dart-core/String-class.html)

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);
Fluttertoast.showToast(
        msg: outgoingCall.source.identity,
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
<a name="displayName"></a>

## `displayName`

### Description

Name which will be displayed when receiving a call from the user.

### Type

[`String`](https://api.dart.dev/stable/2.15.1/dart-core/String-class.html)

### Example

```dart
let callRequest = CallRequest(token, destination);
let outgoingCall = await InfobipRTC.call(callRequest);
Fluttertoast.showToast(
        msg: outgoingCall.source.displayName,
        toastLength: Toast.LENGTH_SHORT,
        gravity: ToastGravity.CENTER,
        timeInSecForIosWeb: 1,
        backgroundColor: Colors.white,
        textColor: Colors.black,
        fontSize: 16.0
    );
```
