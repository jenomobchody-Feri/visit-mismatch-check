# Participants and faces: step-up check

Asks a participant for a face check only when a risk rule fires, so most sessions are never interrupted.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

- [ ] The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
- [ ] Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
- [ ] Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24.
- [ ] Plug in an arm64 phone and run the `app` configuration.
- [ ] Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

## Questions

### Who owns the face data?

That belongs in the consent form and your data processing agreement, not in the README.

### Where do the rules come from?

They are my guess at sensible defaults. Replace them with whatever your fraud team actually sees.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Usable as a starting point; not hardened for production.

## Files

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `RiskRules.kt`
- `StepUpViewModel.kt`
- `Ui.kt`

When you outgrow a single on-device check, [idv-agent](https://github.com/faceonlive/idv-agent) is the FaceOnLive reference for the complete identity-verification flow.
