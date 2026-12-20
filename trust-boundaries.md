# Trust and security boundaries

## Current reference implementation

- A valid DAG establishes declared dependency structure, not the correctness of a task or an agent.
- Adapter functions are caller-supplied executable code. Run only trusted adapters. The reference does not sandbox, rate-limit or isolate external effects.
- Reported unit usage is validated against allocated abstract units; that is not a billing or spending-control guarantee.
- Acceptance policies are caller-controlled. By default, valid JSON-compatible adapter output is accepted; production workflows must supply meaningful checks.
- The journal is hash-linked. A trusted head or signature is required to distinguish an authentic journal from a fully rewritten one.
- MCP tools are read-only and inspect caller-provided inputs. Do not expose the local server as an unauthenticated remote service.
- The contract registry records a designated reporter's evidence reference and a creator's acceptance. It does not evaluate evidence or protect funds.

## Before production

Engineers must define authentication, authorization, adapter isolation, persistent execution state, retries and idempotency, evidence authenticity, failure semantics, privacy policy, operator controls and monitoring.

Any financial settlement design requires a separate asset model, escrow/cancellation/dispute semantics, threat modeling, independent security review, and deployment verification. The current repository contains no production payment path.
