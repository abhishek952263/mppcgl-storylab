# फोन से GitHub पर upload और APK install

### Upload
1. Android browser में github.com खोलकर sign in करो, New repository बनाओ (उदा. `mppgcl-storylab`).
2. ZIP को फोन के Files app से extract करो.
3. Repository → Add file → Upload files. Extracted project root की files/folders upload करो; ZIP को अकेला upload मत करना. `.github/workflows/build-apk.yml` hidden folder है—यदि mobile upload UI इसे छिपाए, GitHub web editor से workflow file बनाओ या Termux/git उपयोग करो.
4. Content release का `content` folder app/src/main/assets/content/ में merge/copy करो.
5. Commit changes.

### Build
6. Repo → Actions → workflow “Build Android APK” → Run workflow.
7. यदि workflow fail हो तो logs में Gradle/SDK issue देखो; project में wrapper नहीं होने पर workflow Gradle setup action से Gradle install करे.
8. Successful run → Artifacts → APK artifact download.
9. ZIP artifact extract; APK tap → Android prompt पर “Install unknown apps” सिर्फ browser/files app के लिए temporary allow → install.
10. Install के बाद permission वापस बंद कर सकते हो.

### Notes
- APK debug build है; personal testing के लिए. Public distribution हेतु signed release keystore सुरक्षित बनाना जरूरी.
- GitHub account/repository public करने से पहले personal data/keys हटाओ. Never upload signing passwords or secrets into source.
- This is offline lesson content; app voice depends on Android TTS voice data availability.
