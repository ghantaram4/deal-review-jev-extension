# Development checklist: Deal Review Jev extension

Status: tested original offline MVP. The detailed checklist below remains the broader release plan; unchecked live-provider and production work is not claimed complete.

Reference: `The-Gen-Academy/3B-Multi-Agent-Deal-Review-Pipeline` at `0469d3d5f62ecc54462c5d03ad8d44a4805b78e0`; variant `D:\AI-Portfolio\reference-repos\3B\Version Jev`. Preserve source history/provenance; no source reuse license was found. Independently author code and assets.

## First implementation slice: fail-closed routing contract

- [ ] Define one authoritative routing decision that ORs all upstream escalation reasons with the vendor outcome.
- [ ] Create offline fake Jev responses: HUMAN_REVIEW, GENERATE_REPORT, missing/bool/nonfinite/out-of-range confidence, unknown choice, malformed payload, timeout, SDK failure and missing key.
- [ ] Test amount >= $10M, low panel confidence, explicit panel escalation, missing terms and specialist failure independently of Jev's reported choice/confidence.
- [ ] Prevent the reference's routing gap: its `route_post_jev` considers only nested vendor `requires_human`, potentially ignoring the preserved upstream escalation flag.
- [ ] Require human review for every error/uncertainty; the adapter cannot issue automatic lending approvals or erase hard-policy outcomes.

## Integration and state milestones

- [ ] Complete the independently authored V2 schema/policy/parallel-state foundations first, including normalized jurisdiction checks and unknown term handling.
- [ ] Define a minimal data-transfer schema using fictional deal data; document exactly what goes to the remote provider.
- [ ] Add optional lazy vendor adapter, explicit 30-second-or-tighter tested deadline, bounded retries and sanitized failure taxonomy.
- [ ] Checkpoint vendor outcome before interrupt; persist request/result hashes and prevent repeated calls on human resume, duplicate event or process restart.
- [ ] Make missing credentials a supported human-only workflow without claiming Jev was evaluated.
- [ ] Add durable per-deal state, authenticated reviewer identity and immutable audit events.
- [ ] Later lock tested package versions. Source names `langchain-ollama`, `langgraph`, `pypdf`, `pydantic`, `streamlit`, `typesafe-sdk==0.7.4`, `python-dotenv`; current compatibility has not been checked.
- [ ] Live Jev uses `TYPESAFE_API_KEY`; optional `JEV_MODEL` defaults to `jev-latest` in the reference. Ollama plus a permitted downloaded local model is still needed for the source panel (source default `gemma4:e4b`). No install, model download or API call is authorized in preparation.

## Acceptance and release gates

- [ ] All adapter/routing/restart/resume cases run offline without credentials or network.
- [ ] A confident vendor report choice cannot bypass any upstream human-review requirement.
- [ ] Vendor errors and missing key always require human review; resuming never triggers a second vendor call for the same saved request.
- [ ] Compare routing against a labeled fictional set and the non-Jev baseline; report coverage, incorrect report routes, latency and measured cost honestly.
- [ ] Add original setup, dependency lock, placeholder env template, synthetic data, threat/failure documentation and provider data-handling notes.
- [ ] Review source/dependency/model/data rights, attribution and secrets. Remove readiness marker only after evidence-backed release review; do not push in preparation.


## Verified offline delivery

- [x] Original `deal_review.py` application and synthetic fixtures implemented.
- [x] 16 automated tests pass; 10/10 labeled synthetic cases match.
- [x] README, empty .env.example, .gitignore and offline evidence are present.
- [x] No source copying, package installation or paid/provider call.
- [ ] Live dependencies, real-provider quality and publication gates remain pending.


## Offline publication preparation

The broad integration checklist above remains a development plan. Publishing an honestly labeled offline MVP is a narrower release scope. See [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) for concrete local checks, pending owner sign-off and hosted-CI verification. Real models/providers remain incomplete and are not prerequisites for calling this specific release an offline simulation.
