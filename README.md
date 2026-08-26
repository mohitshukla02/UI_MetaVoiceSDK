# UI_MetaVoiceSDK

A sandbox for driving Unity UI with Meta's Voice SDK — working out what
dictation is actually good for in a headset before building anything on it.

## Status

**Exploratory.** This is a spike, not a product. The project is the Voice SDK's
dictation sample imported into a Unity XR project, plus a scratch scene for
trying UI bindings against it. There is no original application code here yet.

The question being tested: on Quest, typing is the worst part of any interface.
Dictation is the obvious replacement, but it only works if the UI can show
partial transcription, recover from mishearing, and make it clear when it's
listening. That's what the sample is being pulled apart to understand.

## Built with

Unity 2022.3.14f1 (URP) · Meta XR SDK 60 (Voice SDK / Wit.ai) ·
Oculus XR Plugin 4.1.2 · Meta Quest

## Running it

Open in Unity 2022.3.14f1. The dictation sample under
`Assets/Samples/Meta - Voice SDK - Dictation` needs a Wit.ai app configured on
its `WitConfiguration` asset before voice input will work.

## Third-party assets

Bundles the Meta XR SDK and its Voice SDK dictation sample, which remain under
Meta's license.

## License

Copyright © 2026 Mohit Shukla. All rights reserved.

This repository is made publicly viewable for portfolio and demonstration
purposes only. No license is granted to use, copy, modify, merge, publish,
distribute, sublicense, or sell copies of UI_MetaVoiceSDK or any part of
it, in whole or in part, without prior written permission from the
copyright holder.
