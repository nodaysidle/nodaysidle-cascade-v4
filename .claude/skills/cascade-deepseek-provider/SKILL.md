---
name: cascade-deepseek-provider
description: Use when changing Cascade V4's DeepSeek request settings (src/provider.ts), the repair loop, or how failures are classified (provider-content vs transport, cancellation, input, Jev service, compiler, export).
---

# DeepSeek request and repair policy

- One DeepSeek request plus at most one repair, and only for provider-content failures. A blueprint the selected preset cannot express (capability audit after the provider answered) counts as a provider-content failure.
- Never repair transport, cancellation, input (including a capability problem in the user's own idea), Jev service, compiler, or export failures.
- `src/provider.ts` fixes `temperature: 0`, `top_p: 1`, `reasoning.effort: "none"`, strict JSON schema, `stream: false`, `store: false`, and 16,384 output tokens. Do not add undocumented sampling fields.
- The mitigation for drift is structural validation, one targeted repair and deterministic normalization, not prompt wording alone.
