# E2E Mock Harness (ARF + Agents)

This project provides a stub-based, contract-first E2E harness that runs the full
pipeline before the real ARF and agents are ready.

> Goal: Validate the HTTP-to-response flow, error handling, fallback logic,
> and parameter propagation using injected Fake clients.

## Architecture

HTTP /api/runTask → Orchestrator  
│  
├─(optional) ARF.discover(...) ← FakeARF (returns AgentProfile-like dicts)  
│  
├─ Planning.invoke(task, params) ← FakePlanning (produces plan)  
├─ Assemble.invoke(task, plan) ← FakeAssemble (produces artifact; flattens params)  
└─ Execution.invoke(task, params) ← FakeExecution (echoes/errs; configurable)  
↓  
response {status, stage, meta, result|error}  

## Structure

- **Ports (interfaces)** in `app/ports.py` define what the orchestrator needs.
- **Fakes** in `app/clients_fake.py` define how to simulate those needs now.
- **Orchestrator** in `app/orchestrator.py` ties the flow together, agnostic of the implementation.
- **FastAPI** in `app/api.py` exposes one entrypoint to drive the flow.
- **Tests** in `tests/test_e2e.py` cover happy/fallback/error paths.
