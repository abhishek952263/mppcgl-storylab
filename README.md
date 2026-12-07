# MPPGCL StoryLab — Android offline learning prototype

A local-first Android WebView app for story-led MPPGCL JE Mechanical preparation. It includes a syllabus mission board/checklist, local progress, a sample story lesson, animated lightweight scene, and Android Text-to-Speech controls.

## Deliverables
- `app/`: Android app source (Kotlin + bundled HTML/CSS/JS)
- `.github/workflows/build-apk.yml`: GitHub Actions debug APK workflow
- `SYLLABUS-AUDIT.md`: official portal/source audit and coverage caveats
- `PHONE-GITHUB-INSTALL.md`: phone-only upload/build/download/install instructions

## Build
GitHub Actions is the easiest phone-only path. Follow `PHONE-GITHUB-INSTALL.md`.
Local build needs JDK 17, Android SDK platform 35/build-tools 35, and Gradle 8.9:
`gradle assembleDebug`

## Offline behavior
- App interface, lesson sample and checklist are bundled in the APK; no network permission is requested.
- Checklist progress is stored in WebView localStorage on the device.
- Voice uses Android's installed TextToSpeech engine. This project does **not** bundle commercial/premium voice packs; offline speech depends on installed engine and downloaded language data.

## Honest scope
This is a functional **prototype**, not a complete production-quality cinematic 3D app. Its scene uses CSS/emoji animation, not a full 3D engine; there are no downloadable internet images or licensed 3D character packs. It has one illustrative sample lesson and a syllabus checklist, not full scripted narration and quiz banks for every syllabus point. The checklist is transcribed from the supplied syllabus PDF; see `SYLLABUS-AUDIT.md` for official-source caveats.

## Privacy
The app currently requests no internet permission. Progress stays in local WebView storage. Clearing app data may reset progress.
