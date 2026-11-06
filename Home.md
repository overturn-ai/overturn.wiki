# Overturn

**QA for AI-drafted replies.**

Your support agents already review every AI draft before it goes out. Overturn, installed from the Zendesk marketplace (Salesforce Service Cloud next), records what the AI wrote, what the agent sent and why it changed, whichever vendor drafted it. The support lead gets the number nobody has today: how often the draft was right, by team and by week, with the reasons it was not. Every fix becomes a regression test that runs before the next model or prompt change, and, if you want it, training data for a model you own.

- Site: https://overturn.run
- Docs: https://docs.overturn.run
- Hosted app: https://app.overturn.run

## Pages

- [[Capture]] — the Zendesk app and `POST /v1/capture`: draft vs sent, in the help desk
- [[Quickstart]] — clone to a replay report in ten minutes
- [[SDK reference]] — TypeScript, Python, CLI
- [[Self hosting]] — docker compose, Railway, environment
- [[Owned models]] — export, challengers, train, gate, shadow, promote
- [[Fingerprint contract]] — how tool calls are matched between recording and replay
- [[FAQ]]

## The loop

1. **Capture the fix where it happens.** The Zendesk app diffs the AI draft against what the agent sent and asks for a one-click reason. The SDKs, OpenTelemetry, `<CorrectButton>` and `POST /v1/capture` do the same from any tool.
2. **Every fix is a test.** Before anyone ships a new model or prompt, the suite replays the past fixes and shows which ones break. Tools are answered from the recording, so nothing fires twice.
3. **Every fix is training data.** Export, put corrections in the prompt, or fine-tune an open model that passes the suite and runs on your infrastructure. Promotion is a human's click.
4. **The scorecard is the QA report.** Untouched rate, fixes by reason, time to send, by team and by week; never a per-agent rate.

Insurance claims is the case study, not a gate: coverage, reserve and denial decisions are the hardest version of the problem, so the reason picker ships with a claims pack and decision fields are scored exactly. The same loop runs for customer support, billing, field service and compliance review.

Versus Zendesk QA (Klaus): it scores conversations after the fact, inside Zendesk, for Zendesk's AI. Overturn is neutral across vendors and help desks, captures at send, and tests *before* the change ships.

API reference: `GET /openapi.json` on any Overturn server.