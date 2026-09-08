
--- QUIZ ---

Topic: 1 Claude Platform & Solution Design

1. An organization needs an assistant that answers questions from stable policy documents and retrieves current order status from an operational database. Which architecture best matches the data characteristics?

* A) Embed both policy documents and order status records, then use vector similarity for every query.

* B) Use retrieval for policy documents and an authorized tool call to the operational database for order status.

* C) Place both data sources in the system prompt and refresh the prompt when orders change.

* D) Use a larger model with a longer context window to eliminate the need for transactional tools.


2. A team is choosing between an augmented LLM call, a deterministic workflow, and an autonomous agent. The process has fixed steps, bounded branching, strict latency requirements, and high error costs. Which choice is most defensible?

* A) A deterministic workflow with explicit validation at important steps.

* B) An autonomous agent with unrestricted iteration to maximize flexibility.

* C) A multi-agent debate system so each step can be independently reconsidered.

* D) A single model call with a detailed instruction to follow the process exactly.


3. An orchestrator launches eight parallel research agents and receives seven responses. The seven responses are internally consistent, so the orchestrator synthesizes a final answer without mentioning the missing response. What architectural failure occurred?

* A) Retrieval drift caused by an insufficiently large embedding model.

* B) Prompt-model misalignment caused by insufficient few-shot examples.

* C) Fan-out coverage loss combined with synthesis without completeness validation.

* D) Excessive context compaction caused by summarizing the agent responses.


Topic: 2 Enterprise Integration & Production

4. A team claims that a new prompt is superior because it improved the success rate by 10 percent over 50 sessions. Which next step provides the strongest basis for a production decision?

* A) Deploy the prompt globally and use dashboards to confirm the improvement after release.

* B) Replace the current model with a smaller model to test whether the improvement is robust.

* C) Define the primary metric and rollback criteria, then evaluate against a representative and sufficiently sized test set.

* D) Accept the result because a positive change is more important than statistical confidence.


5. A production application is experiencing long-tail latency and unexpected cost increases. Average token counts appear acceptable. Which investigation is most appropriate?

* A) Analyze token and latency distributions, especially p95 behavior and heavy-tail inputs, rather than relying on averages.

* B) Increase model temperature so requests complete with shorter responses.

* C) Move all user inputs into a cached system prompt regardless of their stability.

* D) Replace the evaluation suite with a single exact-match test.


6. A team changes the model from Sonnet to Haiku to reduce cost but keeps the prompt, examples, and evaluation thresholds unchanged. Why is this release risky?

* A) Haiku cannot support system prompts or structured outputs.

* B) Prompt-model pairings are atomic release artifacts, and the smaller model may require different scaffolding and thresholds.

* C) A model downgrade always causes API incompatibility.

* D) Lower-cost models cannot be monitored with the same observability tools.


Topic: 3 Responsible AI, Safety, and Risk for Architects

7. An application screens user input and filters the final generated response, but the model can invoke tools that update customer records. Which control is essential before allowing the tool call to execute?

* A) A longer system prompt explaining the organization's security policy.

* B) A post-response classifier that evaluates the wording of the generated answer.

* C) A deterministic authorization gate that validates identity, permissions, scope, and requested operation.

* D) A retrieval index containing all historical customer-record changes.


8. A product team assumes that Claude's model-level alignment guarantees that the application will not expose unauthorized data. Which architectural correction is most accurate?

* A) Model-level alignment is sufficient when the system prompt includes the data classification policy.

* B) Application-layer controls such as RBAC, data masking, and tool authorization remain the architect's responsibility.

* C) Unauthorized data exposure can be prevented by increasing the context window.

* D) Retrieval systems automatically enforce authorization when documents contain access metadata.


Topic: 4 Stakeholder Engagement, Lifecycle & GTM

9. A stakeholder approves a cloud delivery route because it simplifies current compliance requirements. The decision record documents the benefits but not the effort required to migrate away from that provider. What is missing from the decision process?

* A) A model-based judge for evaluating response quality.

* B) A description of the model's constitutional priorities.

* C) A record of reversal cost and the tradeoffs associated with future exit.

* D) A larger set of prompt examples for stakeholder review.


10. A team presents dashboards showing latency, token usage, error rates, and quality scores. However, no team or process is responsible for deciding what to do when quality deteriorates. Which statement best describes the gap?

* A) The system has observability but lacks a feedback loop that converts signals into triage, decisions, action, and review.

* B) The system needs an autonomous agent to replace all operational decisions.

* C) The system lacks a vector database for storing operational metrics.

* D) The system needs to remove dashboards because raw telemetry creates unnecessary complexity.


Topic: 5 Team Enablement & Operational Productivity

11. During a handoff, a successor removes a control because it appears to be an optional implementation preference. The original architect knew that the control prevented a serious compliance failure but did not document the rationale. Which documentation practice would have reduced this risk?

* A) Record only the selected technology and deployment region.

* B) Treat every implementation detail as permanently immutable.

* C) Distinguish load-bearing architectural choices from negotiable preferences and document the failure mode each choice addresses.

* D) Replace decision rationale with a general statement that the system follows industry best practices.


12. A team wants to manage a long-running conversation that includes stable instructions, recent dialogue, occasional knowledge lookups, and accumulated intermediate results. Which context strategy is most appropriate?

* A) Include the entire conversation and every available document in every request.

* B) Design to the maximum context-window size because unused capacity guarantees future growth.

* C) Use stable cacheable prefixes, retain progressive state, retrieve information just in time, and compact accumulated context periodically.

* D) Increase output temperature so the model can preserve more information in fewer tokens.


--- Answer Key & Explanations ---

Topic: 1 Claude Platform & Solution Design

Question 1: B

Explanation: Stable policy documents are appropriate for retrieval, while order status is live transactional state and should be fetched through an authorized tool call. Vector retrieval can return stale information and cannot guarantee current operational truth.


Question 2: A

Explanation: A deterministic workflow is the best fit for predictable steps, bounded branching, strict latency requirements, and costly errors. An autonomous agent introduces unnecessary non-determinism and a larger liability surface.


Question 3: C

Explanation: The orchestrator has lost coverage of one expected subtask and has synthesized without verifying completeness. Shared tracing, explicit coverage tracking, and a synthesis gate are needed to prevent confident results based on incomplete fan-out execution.


Topic: 2 Enterprise Integration & Production

Question 4: C

Explanation: Probabilistic model behavior can make a small-sample improvement appear meaningful when it is actually noise. A production decision should use predefined metrics, rollback criteria, representative evaluation data, and enough observations to support the conclusion.


Question 5: A

Explanation: Average values hide long-tail behavior. Heavy-tail token distributions and p95 latency are important for estimating production cost and service-level performance under realistic inputs and concurrent load.


Question 6: B

Explanation: Prompt behavior depends on model capability. A prompt that works well for Sonnet may need additional examples, clearer scaffolding, or different thresholds for Haiku, so the model change must be evaluated as a new release artifact.


Topic: 3 Responsible AI, Safety, and Risk for Architects

Question 7: C

Explanation: Input and output screening do not control side effects created by tools. A deterministic authorization gate must validate the request at the tool boundary before any customer record is changed.


Question 8: B

Explanation: Model-level alignment governs the model's behavior but does not replace application security. Authorization, RBAC, data masking, and tool permissions must be implemented and enforced by the application architecture.


Topic: 4 Stakeholder Engagement, Lifecycle & GTM

Question 9: C

Explanation: Reversal cost is part of the real tradeoff. Without documenting the effort and constraints involved in changing the decision later, stakeholders cannot provide fully informed approval.


Question 10: A

Explanation: Observability provides signals, but it does not automatically create remediation. A feedback loop adds the operational process that interprets signals, assigns actions, reviews outcomes, and updates the system.


Topic: 5 Team Enablement & Operational Productivity

Question 11: C

Explanation: Load-bearing decisions protect the system from specific failure modes and must be distinguishable from negotiable preferences. Documenting the rationale helps successors preserve controls that are necessary for compliance, security, or reliability.


Question 12: C

Explanation: Context is a finite resource, and uncontrolled accumulation can produce token growth and quality degradation. Layered context management combines cacheable stable content, progressive state, just-in-time retrieval, and compaction to preserve useful working context.
