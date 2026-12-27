# Fluência — Brazilian Portuguese demo

A standalone, interactive demonstration of the Fluência learning experience for English speakers.

- [Launch the course](index.html)
- [Review the corrections](corrections.html)
- [Listen to the speech-speed comparison](Boa_tarde_speed_comparison.mp3)

This public repository contains only the static demo. The production application, server, database, credentials and private learner data remain in the separate private Fluência repository.

Progress is stored locally in the browser. Speaking practice is optional; browser speech recognition may send audio to the browser's recognition service. Learners can type instead.

## Local preview

Run `python3 -m http.server 8000` from the repository root and open http://localhost:8000/.
