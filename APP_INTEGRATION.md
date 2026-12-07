# Integrate lessons into Android project
1. Extract `MPPGCL-StoryLab-FINAL-RELEASE.zip`.
2. Copy `content/` into `mppgcl-storylab/app/src/main/assets/content/`.
3. The JSON files are static offline data; they do not magically render as interactive lessons unless UI code loads them.
4. To enable topic browser in WebView, fetch `content/lesson_cards.json` from local asset with `fetch('content/lesson_cards.json')`; render title/story/definition/formula/diagram prompt/MCQs.
5. For TTS, pass narration_script to Android bridge. Device must have Hindi/English TTS voices installed; bundled offline voice model licensing/size is separate.
6. Diagram briefs and animation prompts are instructions, not image/video binaries. Offline cinematic video requires generated mp4/glb assets added to assets and may make APK very large.
7. Validate equations and answer keys before high-stakes exam use.
