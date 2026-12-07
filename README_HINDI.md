# MPPGCL StoryLab — Course Content Release

यह release आपके दिए 4-page MPPGCL Mechanical syllabus PDF की topic hierarchy पर आधारित है: 8 technical units + MP GK/Power sector, General Science, Reasoning, Quantitative Aptitude, Hindi/English. Official portal पर latest advertisement/indicative syllabus का अंतिम मिलान स्वयं भी करें; uploaded source में OCR/text distortion है और official downloadable attachment का line-by-line authenticated extraction उपलब्ध नहीं था।

## इस पैक में
- `content/lesson_cards.json`: हर mapped topic के लिए story scene, exam definition, key equation, diagram brief, narration script, 2 MCQ seeds और animation prompt.
- `content/unit_story_scripts.json`: unit-opening narration और topic sequence.
- `content/syllabus_map.json`: hierarchy.
- `content/coverage.csv`: editable tracker.
- `FORMULA_AND_CONCEPT_HANDBOOK.md`: searchable formulas/concepts.
- `APP_INTEGRATION.md`: app asset path/integration.
- `PHONE_GITHUB_INSTALL.md`: phone-only GitHub workflow.

## Content status transparency
इसमें 100+ mapped lesson cards (topic count actual JSON में) और 2 MCQ seeds/card हैं। ये robust authored core cards और narration/diagram/animation briefs हैं, लेकिन हर card का MCQ set distractor quality, answer correctness और official paper alignment के लिए Mechanical faculty/standard textbook validation माँगता है। यह generated content अपने-आप complete photoreal 3D video/audio assets नहीं है; Android TTS runtime voice availability/device voice packs पर निर्भर है। किसी offline-only install में online-generated video/voice assets तभी offline होंगे जब उन्हें पहले create करके APK/assets में package किया जाए।

## Official source
MPOnline MPPGCL Indicative Syllabus portal: https://chayan.mponline.gov.in/Portal/Services/MPPGCL/IndicativeSyllabus.aspx

## GitHub
ZIP extract → contents upload at repository root (not ZIP itself) → Actions workflow. If Gradle wrapper is absent, GitHub workflow uses installed Gradle; review workflow before first run. APK artifact is a debug build.
