# Architecture

## Thesis

Autonomous work needs a coordination structure: explicit task dependencies, capability requirements, resource limits and acceptance criteria. Nesoma represents structured work as a directed acyclic graph (DAG).

## Workflow lifecycle

1. **Intent:** supply an objective and declared constraints.
2. **Plan:** provide a task graph. Model-driven decomposition is planned; the current core accepts caller-defined graphs.
3. **Validate:** reject unknown dependencies, cycles and allocations above the total budget.
4. **Route:** determine readiness; match declared capabilities.
5. **Execute:** invoke explicitly supplied local adapters in independent batches, passing accepted prerequisite outputs.
6. **Evaluate:** apply a caller-defined acceptance function and record canonical output digests.
7. **Commit:** optionally reference the graph, policy and evidence using the non-custodial registry. This is not payment settlement.

## Layers

| Layer | Current responsibility | Development state |
| --- | --- | --- |
| Core | Graph validation, readiness, scheduling, local adapter execution, reported resource accounting, journal | Local reference |
| SDK | Fluent workflow definition and local client | Local package |
| MCP | Read-only inspections over local stdio | Local server |
| Contracts | Graph, policy and evidence references with authorization | Local EVM tested |
| Web | Static product website and local graph preview | Website source |
| External agent runtime | Discovery, model adapters, orchestration services | Planned |
| Financial settlement | Conditions, escrow, disputes, refunds and asset transfers | Planned |

Budgets are abstract integer units in the current code. The runner enforces limits on reported usage but cannot constrain an adapter's real external spend.

## Intended ecosystem

Robinhood Chain is the intended chain. The registry is an EVM reference contract tested only in a local environment. Chain-specific deployment and settlement are not implemented.

See [trust boundaries](trust-boundaries.md) before extending the reference.
