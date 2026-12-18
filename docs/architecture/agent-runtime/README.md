# Execution, recovery and reproducibility

A long engineering task keeps its context and its evidence without treating each conversation as a new source of truth. PuranOS keeps collaborative task state, execution state and engineering results apart so that work can resume, be checked and be reproduced.

## Coordination and execution

Agent tasks run on an in-house board. Staff can also mention PuranOS in Microsoft Teams, and a specialist agent does the work. Requests from anyone without authority go to the principals as approve or decline cards. A portfolio company keeps its own systems, and a named person approves each record an agent drafts there.

The communication runtime routes work to the configured specialist. PostgreSQL-backed execution records keep work items, attempts, state transitions and side-effect history. Durable and scheduled workflows run where they are configured.

Each workflow owns its deduplication and recovery behavior. A durable queue does not make every external action safe to repeat. A mutation with an uncertain result needs an explicit recovery path.

## Calculation runner

The shared calculation runner keeps attempt information and stage artifacts. It resumes verified work. A change to a relevant input forces a replay instead of reusing an obsolete result. A stage that may already have stored engineering state has its own defined recovery behavior.

## Model code pins

An engineering sizing series can pin the model code it reached to a recorded source revision. The check covers the code the calculation actually used, including model and kernel paths. Run receipts keep the pin and the execution context.

Runtime library versions are recorded and changes are reported. This warns about reproducibility; it does not block every dependency change. An older series gains its library baseline only when it first runs through the newer receipt path, and the interval before that cannot be verified after the fact.

Fixed code alone does not prove an engineering result. Inputs, solver behavior, model configuration and applicability still matter.

## Authority and learning

Task policy and server-side checks constrain actions where implemented. Persona text is not the only security boundary. Engineering preparation, software checks and release are separate steps.

A reviewed correction enters shared tools, tests or instructions. An existing project adopts it through a new revision or an explicit replay. The record keeps what was calculated then apart from what is known now.

[Specialist handoffs](../personas/README.md) · [Current capabilities](../../current-state.md)
