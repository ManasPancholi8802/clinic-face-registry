# clinic-face-registry

![platform](https://img.shields.io/badge/platform-Android-3DDC84) ![language](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![minSdk](https://img.shields.io/badge/minSdk-24-blue) ![license](https://img.shields.io/badge/license-MIT-green)

Keeps a small on-device gallery of patients: enrol someone once, then ask who is this for any photo. Reception captures a patient's face and the record opens on a match instead of a name search.

> Work in progress. Things move around between releases.

## Features

- Enrol and identify entirely on the device
- Quality and duplicate checks on enrolment
- Liveness-gated 1:N search
- Delete one or clear everything

## Quick start

- [ ] The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
- [ ] Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- [ ] Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
- [ ] Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
- [ ] Enrol one person from a photo, then use *Who is this?* with a different photo of them.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.82 | similarity needed to count as the same patient |
| `Policy.LIVENESS` | 0.55 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 10 | seconds before the same patient can trigger again |
| `Policy.MAX_FAILS` | 3 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `PeopleRepo.kt`
- `Policy.kt`
- `Ui.kt`

## Roadmap

- [x] Enrol and identify entirely on the device
- [ ] Edit name and note in place
- [ ] Search and page through the gallery
- [ ] Bulk import from a folder of photos
- [ ] Show the top three candidates, not only the best

## Related

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent.

## License

MIT. See `LICENSE`.
