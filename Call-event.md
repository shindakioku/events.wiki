You can call some event in 3 ways.

## First
```dart
event.call('event_name', positionalArguments, namedArguments)
```

But it's the all! Also you can say to library what the method you want: async or not. By default it's not async.

```dart
event
   .asyncCall(true)
   .call('event_name')
   .then((r) => print(r))
   .catchError((e) => print(e));

event.asyncCall(false).call('event_name');
```

Also you have two methods:
**callAsync** and **callCommon**. The **call** using one of this.

```dart
class Event {
  String data;
  int number;

  Event(this.data, this.number);
}

class Listener {
  Listener(Event event) {
    print(event.data);
  }
}

main() => event.call('event', positionalArguments: ['Data', 1]);
```