### Hi, I'm Sebastian

Building [**Bimo**](https://getbimo.app) — a calorie tracking iPhone app built around a proactive agentic chat interface where the agent can do everything for you, from logging meals by text, voice, or photo to managing edits, goals, and check-ins.

<a href="https://getbimo.app"><img src="https://getbimo.app/og/en.jpg" alt="Bimo" width="520" /></a>

Currently in iPhone beta via [TestFlight](https://getbimo.app/beta).

Under the hood, Bimo is a React Native app on Supabase and PostgreSQL powered by a **multi-model AI system** rather than a single LLM wrapper. Separate models and routes handle real-time tool-calling chat (33 tools over an undoable data model), photo estimation, voice transcription, and background jobs for long-term memory, proactive check-ins, and weekly recaps—all behind fail-closed rate limits and per-user spend caps.

Prompt, tool, and model changes are benchmarked for accuracy, latency, and cost across automated chat, vision, and multi-day simulation harnesses before shipping.
