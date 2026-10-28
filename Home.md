# Overturn

**Your experts fix the AI every day. Overturn keeps every fix.**

Overturn is the system of record for how your company corrects AI. When an expert rewrites an AI draft, rejects a decision or corrects a diagnosis, Overturn captures what the AI produced, what the expert changed it to, and why, where the work already happens. Every fix becomes a regression test that runs before any model or prompt change, and training data for a model you own. Juniors and agents handle more cases on their own; your experts only see the new ones.

- Site: https://overturn.run
- Docs: https://docs.overturn.run
- Hosted app: https://app.overturn.run

## Pages

- [[Capture]] — the Zendesk app and `POST /v1/capture`: draft vs sent, where the expert works
- [[Quickstart]] — clone to a replay report in ten minutes
- [[SDK reference]] — TypeScript, Python, CLI
- [[Self hosting]] — docker compose, Railway, environment
- [[Owned models]] — export, challengers, train, gate, shadow, promote
- [[Fingerprint contract]] — how tool calls are matched between recording and replay
- [[FAQ]]

## The loop

1. **Capture the fix where it happens.** The Zendesk app diffs the AI draft against what the adjuster sent and asks for a one-line reason. The SDKs, OpenTelemetry, `<CorrectButton>` and `POST /v1/capture` do the same from any tool.
2. **Every fix is a test.** Before anyone ships a new model or prompt, the suite replays the past fixes and shows which ones break. Tools are answered from the recording, so nothing fires twice.
3. **Every fix is training data.** Export, put corrections in the prompt, or fine-tune an open model that passes the suite and runs on your infrastructure. Promotion is a human's click.
4. **Experts only see the new edge cases.** Those get captured too. The company's expertise compounds inside a model it controls.

Claims teams first: coverage, reserve and denial decisions are structured enough to score exactly, frequent enough to compound, and worth keeping for compliance on their own.

API reference: `GET /openapi.json` on any Overturn server.