# MPPGCL StoryLab — syllabus source audit (7 Dec 2026)

## Official source checked
- MPOnline MPPGCL recruitment portal: https://chayan.mponline.gov.in/Portal/Services/MPPGCL/links.aspx
- Official “Indicative Syllabus for CBT” page: https://chayan.mponline.gov.in/Portal/Services/MPPGCL/IndicativeSyllabus.aspx
- Official 2025 advertisement/rulebook, Advertisement 3233 dated 17 July 2025: linked from the official portal.

The official portal lists **Junior Engineer (Plant) – Mechanical, post code P09** and separately lists a General Awareness & Aptitude syllabus applicable to P09 among other post codes. Official portal calls the syllabus **indicative**. It cautions that questions are at the level of the relevant diploma/degree qualification. The P09 downloadable item is an on-page “Input” control; web text extraction did not expose its underlying attachment contents. Therefore this audit does NOT claim a line-by-line validation against the hidden P09 attachment.

## Coverage basis in this build
The interactive checklist in `app/src/main/assets/index.html` was transcribed from the user's supplied 4-page PDF, `MPPGCL_JE_Mechanical_Official_Syllabus.pdf` (8 technical units and Part B). It contains 165? individual checkboxes generated from each listed subtopic (count shown dynamically in the app; do not hardcode a count). The PDF's Part B includes MP GK/power sector, class-10 science, reasoning, quantitative aptitude and Hindi/English.

## Important reconciliation
The user's supplied PDF is a detailed topic expansion, not itself proof that every bullet appears verbatim in the latest official P09 attachment. Treat its checklist as a broad coverage map. The official P09 attachment should be downloaded manually from the official Indicative Syllabus page and compared when accessible. Do not remove broader preparation topics solely because the portal calls the syllabus indicative.

## Topics explicitly present in the uploaded syllabus
1. Engineering Mechanics & Strength of Materials
2. Theory of Machines & Machine Design
3. Thermodynamics
4. Power Plant Engineering
5. IC Engines, Refrigeration & Air Conditioning, Heat Transfer
6. Fluid Mechanics & Hydraulic Machines
7. Production Engineering & Material Science
8. Metrology & Industrial Engineering
9. Part B: MP GK and power sector, General Science, Reasoning, Quantitative Aptitude, Hindi/English

The app provides a tickable syllabus tracker, not yet complete narrated/story lessons for every checkbox. New story content must be authored topic-by-topic and reviewed for technical accuracy.
