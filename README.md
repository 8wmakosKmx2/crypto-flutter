# Flutter example: exchange liveness check

Adds passive liveness to account checks on a trading app. This is the Flutter version, written in Dart.

Liveness runs on the selfie before the user reaches the document step.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Quick start

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Notes

The gallery lives on the device, so enrolled faces are gone after an uninstall.

I tested this on a couple of devices only. Your results may differ.
