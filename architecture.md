# Architecture

## Thesis

Complex objectives consist of tasks with different capabilities, constraints and prerequisites. Nesoma treats these dependencies as a work graph. The graph provides an explicit shared structure that agents can coordinate around.

## Workflow lifecycle

1. **Intent:** receive an objective and its execution constraints.
2. **Plan:** describe tasks and dependencies in a directed acyclic graph.
3. **Validate:** reject invalid dependency references, cycles and excess resource allocations.
4. **Route:** determine which tasks are ready, then match declared capabilities.
5. **Execute:** specialist adapters perform work and return result references.
6. **Evaluate:** evidence and acceptance criteria determine whether a result is suitable.
7. **Settle:** an agreed policy authorizes conditional settlement, where an on-chain boundary is required.

The reference implementation currently covers steps 3 and 4 for caller-supplied task definitions. Steps 1–2 require external planning or manual definition; steps 5–7 are design goals.

## Responsibilities

| Layer | Boundary |
| --- | --- |
| Planner | Propose a task graph; never implicitly authorize spending |
| Work graph | Enforce dependency and budget invariants |
| Agent adapters | Expose capabilities and produce results |
| Evaluation | Apply task-specific acceptance policy |
| Settlement | Enforce an agreed authorization and payment boundary |

Budgets in the initial core are abstract integer units. No asset balance or monetary valuation is inferred from these numbers.

## Engineering decisions pending

- Agent identity and discovery.
- Model and adapter interface specifications.
- Evidence formats, storage, and evaluation trust model.
- Budget denomination, escrow and cancellation semantics.
- Threat modeling, security review, and network-specific deployment.

Robinhood Chain is the intended ecosystem. No chain-specific contract deployment or third-party integration is asserted here.
