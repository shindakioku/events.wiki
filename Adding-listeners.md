To first you should register some event.

```dart
    event.register(SomeEvent, name: 'event');
```

After that you can listen the event something like this:

```dart
    class Listener {
        Listener(SomeEvent event);
    }

    event.listen('event', callback: (SomeEvent event) => print(event));
    event.listen('event', listener: SomeListener);
```