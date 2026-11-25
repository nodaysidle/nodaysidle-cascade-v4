# NODAYSIDLE Cascade V4 — repo rules

- There is no native macOS preset. Do not add one back without an explicit product decision.
- Fix the compiler, not a packet. Packets under `/tmp` or the user's project folders are disposable.
- The output is exactly five documents, then `kit/`, then `blueprint.json`. Preview bytes equal export bytes; repeated rendering is byte-identical.
- Kits are real starter code selected from declared fields. A kit change needs a real build (`npm run kit:check`, slow).
- Keys are memory-only. Never log, persist, export, or print them.
- `npm run probe:live` is paid: it reads `DEEPSEEK_API_KEY` and `TYPESAFE_API_KEY`.
- Blueprint validation and provider-schema rules: skill `cascade-blueprint-rules`. DeepSeek request, repair and failure policy: skill `cascade-deepseek-provider`.
