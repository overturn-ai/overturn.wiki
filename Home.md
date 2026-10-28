# Overturn

The system of record for how your company corrects AI. Every time a human fixes your agent's answer, Overturn freezes the case with the fix attached and replays the whole suite against any model or prompt before you ship.

- Site: https://overturn.run
- Docs: https://docs.overturn.run
- Hosted app: https://app.overturn.run

## Pages

- [[Quickstart]] — clone to a replay report in ten minutes
- [[SDK reference]] — TypeScript, Python, CLI
- [[Self hosting]] — docker compose, Railway, environment
- [[Owned models]] — export, challengers, train, gate, shadow, promote
- [[Fingerprint contract]] — how tool calls are matched between recording and replay
- [[FAQ]]

## How it works

1. **Record.** The SDK (TS or Python) or an OpenTelemetry exporter sends every run and step: model calls, tool calls, outputs.
2. **Correct.** Where the human already works: approve, edit, reject or escalate a step. Each correction becomes a frozen case with tool recordings and the expected answer.
3. **Replay.** Run the suite against any model or prompt. Tools are answered from the recording so nothing fires twice. The report lists regressions first, with baseline, target and the human fix side by side, and gates pull requests.

API reference: `GET /openapi.json` on any Overturn server.