
--- QUIZ ---

1. An enterprise assistant must answer questions about internal policies and also provide current account balances. Which architecture best preserves data correctness?

* A) Store both policies and account balances in a vector database and refresh the index hourly.

* B) Use retrieval for policies and authorized transactional tool calls for account balances.

* C) Use a larger model with a longer context window to reason over both data types.

* D) Cache account-balance responses in the system prompt to reduce latency.

2. A team wants to replace a deterministic rules engine with a prompt instructing Claude to apply complex pricing calculations accurately. What is the primary architectural concern?

* A) The model may produce plausible but inconsistent calculations because next-token prediction is not deterministic computation.

* B) The model will always refuse because pricing calculations are outside its knowledge boundary.

* C) The context window will be exhausted before the model can calculate the result.

* D) Retrieval will return stale policies unless every calculation is embedded.

3. An architect is selecting an implementation approach for a well-defined process with fixed steps, bounded branching, and costly errors. Which pattern is the most appropriate starting point?

* A) An autonomous agent with unrestricted tool access.

* B) A multi-agent system with independent planners and critics.

* C) A deterministic workflow with evaluation at each significant step.

* D) A single augmented call with no intermediate validation.

4. In a fan-out multi-agent system, one research subagent fails while the orchestrator remains healthy. Which design most effectively prevents an incomplete but confident final response?

* A) Allow the orchestrator to synthesize immediately using the available responses.

* B) Retry the entire orchestration loop without recording which subagent failed.

* C) Increase the temperature of the remaining agents so they can infer the missing information.

* D) Propagate a shared trace identifier, track expected coverage, and block synthesis until the failure is recovered or explicitly reported.

5. Which statement correctly distinguishes an entry point, a build-time interface, and a delivery route in the Claude platform?

* A) Claude Code is a delivery route, MCP is an entry point, and Bedrock is a model tier.

* B) Claude.ai is a build-time interface, the SDK is a delivery route, and Vertex AI is an entry point.

* C) A custom web application can be the entry point, an SDK or MCP can be the build-time interface, and Bedrock can be the delivery route.

* D) The delivery route determines whether the application must use Claude Code rather than an SDK.

6. A team reports that a new prompt improved task success by 10 percent across 50 sessions. Before approving the prompt for production, what should the architect do?

* A) Approve it because any positive improvement is meaningful for probabilistic systems.

* B) Define the primary metric and rollback criteria, then validate the result with a sufficiently representative and statistically appropriate evaluation set.

* C) Replace the model with a smaller tier to confirm that the prompt improvement is general.

* D) Deploy the prompt globally and use observability dashboards to determine whether it works.

7. A team changes from Sonnet to Haiku to reduce cost while keeping the existing prompt unchanged. Why is this release strategy unsafe?

* A) Model tiers always use incompatible APIs.

* B) Smaller models cannot use system prompts or tools.

* C) Prompt-model pairings are not interchangeable, so the new model may require different scaffolding and can regress without reevaluation.

* D) Cost reduction always increases latency regardless of workload.

8. A long-running conversational workflow is approaching its context limit despite using a large context window. Which strategy best addresses the underlying problem?

* A) Design permanently against the maximum context capacity because the window is a guaranteed working-memory budget.

* B) Add every prior turn to every request so the model has complete historical information.

* C) Use layered context management with stable cached prefixes, progressive state, just-in-time retrieval, and periodic compaction.

* D) Increase response temperature so the model can summarize more efficiently.

9. An organization has input screening and post-generation output filtering, but a generated tool call can still modify customer records. Which control is missing?

* A) A deterministic authorization gate at the tool boundary that validates identity, permissions, scope, and requested action.

* B) A larger retrieval index containing the organization's authorization policies.

* C) A higher temperature setting to encourage the model to explain its action.

* D) A longer system prompt describing the importance of customer data.

10. A stakeholder approves a cloud delivery route because it appears to simplify compliance, but the architecture record does not mention the effort required to migrate away from that provider later. What is the principal documentation failure?

* A) The design lacks a model-based judge.

* B) The team failed to use a multi-agent pattern.

* C) The architecture does not distinguish an entry point from a delivery route.

* D) The decision omits reversal cost, so the stakeholder cannot evaluate the full tradeoff.

11. A production dashboard captures latency, error rates, token usage, and quality signals, but no team owns a process for responding to deteriorating quality. What is missing?

* A) A larger context window.

* B) A feedback loop that converts signals into triage, decisions, actions, and review.

* C) A second vector database for observability data.

* D) A prompt that tells the model to monitor its own metrics.

12. During a handoff, a successor proposes removing a control because it appears to be an implementation preference. The original architect knows the control prevents a serious compliance failure but never documented the rationale. Which documentation practice would have prevented this outcome?

* A) Recording only the selected technology and version numbers.

* B) Documenting all decisions as immutable preferences.

* C) Labeling load-bearing architectural choices separately from negotiable preferences and documenting the failure mode each protects against.

* D) Replacing the rationale with a general statement that the system follows best practices.


--- ANSWER KEY ---

Question 1: B

Explanation: Stable organizational policies are appropriate for retrieval, while current account balances require transactional access to live systems through authorized tools. A vector index can contain stale snapshots and cannot guarantee current state.

Question 2: A

Explanation: Claude generates probabilistic continuations rather than performing deterministic computation. Reliable arithmetic and rule execution should be delegated to code or another deterministic mechanism instead of relying on prompt instructions alone.

Question 3: C

Explanation: A deterministic workflow matches a process with predictable steps and bounded branching. It offers stronger observability and lower non-determinism than an autonomous agent while still supporting multiple validated stages.

Question 4: D

Explanation: Fan-out failures can cause the orchestrator to produce a seemingly coherent result from incomplete evidence. Shared tracing, explicit coverage tracking, and a synthesis gate make missing work visible and actionable.

Question 5: C

Explanation: These are independent architectural dimensions. The user-facing application is the entry point, SDK or MCP represents how the system is built and integrated, and Bedrock represents where the model service is delivered.

Question 6: B

Explanation: A small sample can produce a false improvement because model outputs vary. Evaluation requires predefined success criteria, representative or stratified test data, adequate statistical confidence, and rollback conditions.

Question 7: C

Explanation: Prompt and model behavior are coupled. A prompt optimized for a more capable model may lack the examples or scaffolding needed by a smaller model, so a model swap must be treated as an evaluated release.

Question 8: C

Explanation: Context is a finite resource whose quality can degrade as state grows. Layered prefixes, progressive state, just-in-time retrieval, and compaction control token growth while preserving the information needed for the current task.

Question 9: A

Explanation: Model alignment and output filtering do not authorize side effects. Tool calls need deterministic application-layer authorization that checks the caller, permissions, scope, and requested operation before execution.

Question 10: D

Explanation: Reversal cost is part of an informed architectural tradeoff. Omitting the cost and effort of changing the decision later creates false alignment even when the initial benefits are accurately described.

Question 11: B

Explanation: Observability supplies telemetry but does not itself produce remediation. A feedback loop adds the operational decision layer that interprets signals, assigns action, reviews outcomes, and updates the system.

Question 12: C

Explanation: Load-bearing decisions protect the system from specific failure modes and must be distinguishable from personal or negotiable preferences. Recording their rationale preserves architectural intent during handoffs and future changes.
