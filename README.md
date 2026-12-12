# Club membership check on Flutter

Checks members at the door of a private club. Built for Flutter in Dart.

A capture at entry is matched to the member photo; staff get a manual fallback on a miss.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Setup

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## A few caveats

The gallery lives on the device, so enrolled faces are gone after an uninstall.

## Full pipeline

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

If the scores look strange, the SDK docs are the place to start.
