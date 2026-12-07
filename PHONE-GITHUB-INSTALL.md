# Phone-only: GitHub upload → APK → install

## A. Create repository from phone
1. Download and extract `MPPGCL-StoryLab-Android.zip` on your phone (Files app or a ZIP extractor).
2. Sign in to GitHub in your browser and create a **new repository**. Choose a name like `mppgcl-storylab`; public/private is your choice. Do not add a README, license, or .gitignore if uploading this project as-is.
3. Open the repository → **Add file** → **Upload files**.
4. Upload the *contents* of the extracted `mppgcl-storylab` folder (including `.github` workflow folder). Ensure `.github/workflows/build-apk.yml` is present at repository root; hidden folders may be hidden by your file picker, so enable “show hidden files” if needed.
5. Commit the upload to `main`.

## B. Build APK in GitHub Actions
1. Repository → **Actions**. If prompted, enable workflows.
2. Choose **Build Android APK** → **Run workflow** → branch `main` → Run.
3. Wait for green success. Open the run.
4. Scroll to **Artifacts** and download `MPPGCL-StoryLab-debug-apk` (a ZIP containing `app-debug.apk`).
5. Extract that artifact ZIP.

## C. Install on Android
1. Tap `app-debug.apk`.
2. If Android blocks it, open the system prompt/settings and allow **Install unknown apps** only for the file manager/browser you used. Install, then turn that permission back off if desired.
3. Launch **MPPGCL StoryLab**.
4. For speech, Android Settings → Accessibility or System → Text-to-speech output → install/download Hindi/English voice data. Some devices/engines may not provide fully offline Hindi voices.

## D. Updates
Edit files in GitHub and commit. A push to `main` starts a new build. Download the new artifact and install it over the existing app (same application ID; debug signing remains consistent within this GitHub workflow).

## Troubleshooting
- No Actions tab/workflow: confirm `.github/workflows/build-apk.yml` uploaded at repository root, not nested one folder too deep.
- Build error: open the run → failed step → copy the full error. Do not guess; use the error to fix dependencies/configuration.
- Artifact missing: build must finish successfully; artifact is retained at the end of the run.
- TTS voice unavailable: install language voice data in Android TTS settings; availability varies by device and engine.

This workflow creates a **debug APK**, suitable for personal testing/install. It is not a Play Store release/signing pipeline.
