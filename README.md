# Campus ID check (Flutter)

Checks that a student using a campus service is the enrolled person. This is the Flutter version, written in Dart.

Library, lab and exam access all send the same capture to one service.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Gotchas

The gallery lives on the device, so enrolled faces are gone after an uninstall.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
