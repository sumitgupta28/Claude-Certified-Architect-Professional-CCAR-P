
--- QUIZ ---

Topic: 1 Claude Platform & Solution Design

1. A claims assistant must answer questions about internal HR policies and provide an employee's current leave balance. The HR team proposes indexing both policies and leave balances nightly in a vector database. What should the architect recommend?

* A) Use vector retrieval for both data sets because semantic similarity provides a unified access pattern.

* B) Place the leave balance in the system prompt and refresh it at the start of each conversation.

* C) Use retrieval for stable HR policies and an authorized transactional tool for the current leave balance.

* D) Use a larger context window so Claude can reason over all historical leave records.


2. A finance team asks Claude to calculate tax adjustments across thousands of transactions. The prototype uses a prompt that says, “Perform every calculation exactly and never make arithmetic errors.” During testing, some outputs are plausible but inconsistent. What is the best architectural response?

* A) Add more emphatic calculation instructions to the system prompt.

* B) Delegate arithmetic and deterministic rule execution to validated code, using Claude for interpretation and orchestration.

* C) Increase the model temperature so the model explores more calculation paths.

* D) Replace the calculation prompt with a retrieval query against historical tax examples.


3. A legal operations workflow must classify a contract, extract clauses, validate required fields, and route exceptions for review. The steps and transitions are known in advance, and auditability is more important than autonomy. Which design is most appropriate?

* A) An unrestricted agent that decides which steps to perform.

* B) A multi-agent debate in which each agent independently produces a complete contract result.

* C) A single augmented call with a long instruction describing all possible outcomes.

* D) A deterministic workflow with explicit validation and human escalation at defined points.


4. An orchestrator sends requests to eight specialist agents. Seven return successfully, and the eighth times out. The seven responses are consistent, so the orchestrator generates a final report without disclosing the timeout. Which control would have prevented this failure?

* A) Require the orchestrator to track expected work items and block synthesis until each item has a result or explicit failure state.

* B) Increase the temperature of the successful agents so they can infer the missing result.

* C) Retry every successful agent to ensure all responses have identical wording.

* D) Increase the output token limit for the orchestrator.


5. A research platform uses parallel agents to gather evidence, but production reports occasionally omit an entire research category. Logs contain separate identifiers for the orchestrator and each subagent. Which change most directly improves diagnosis and completeness?

* A) Remove identifiers to reduce logging overhead.

* B) Ask the final model to state that its answer is complete.

* C) Propagate a shared trace ID and validate category coverage before final synthesis.

* D) Replace parallel execution with a single agent regardless of latency.


6. A product manager says that selecting Amazon Bedrock automatically determines whether the application should use Claude Code, MCP, or the Claude SDK. What is the most accurate correction?

* A) Bedrock is an entry point, while Claude Code is always the build-time interface.

* B) Bedrock is a delivery route; the entry point and build-time interface are separate architectural decisions.

* C) MCP is a delivery route that can be used only with Bedrock.

* D) The delivery route determines the user interface and development workflow.


7. A team moves from a more capable model to a lower-cost model. The API contract remains compatible, but quality drops on complex tasks. The team argues that the unchanged prompt proves the release is equivalent. What should the architect explain?

* A) API compatibility guarantees behavioral equivalence.

* B) A lower-cost model can be used only for retrieval tasks.

* C) The prompt-model pairing must be reevaluated because model capability affects required examples, scaffolding, and thresholds.

* D) Quality differences can be eliminated by increasing output temperature.


8. A support assistant has a stable policy prefix, recent customer conversation, occasional account lookups, and a long-running case history. After several turns, responses become less reliable and token costs rise sharply. Which redesign best addresses the issue?

* A) Include all historical content in every request to preserve maximum context.

* B) Set the context budget equal to the maximum context-window size.

* C) Use stable cacheable prefixes, progressive state, just-in-time retrieval, and periodic compaction.

* D) Replace retrieval with a larger model and allow unlimited conversation history.


9. A team is deciding whether to implement a customer onboarding task as an augmented call, workflow, or agent. The task has moderate branching, strict compliance requirements, costly errors, and a requirement to explain every decision. Which evaluation framework should guide the decision?

* A) Model popularity, prompt length, and number of available integrations.

* B) Predictability, error cost, observability, latency, and operational cost.

* C) User interface design, programming language, and cloud region.

* D) Number of agents, context-window size, and response length.


10. A knowledge assistant retrieves highly similar documents to answer a question about a customer’s current account balance. The documents are snapshots from the previous day, and the model answers confidently. What is the primary architectural defect?

* A) The embedding model is too small to understand account balances.

* B) The system needs more few-shot examples about financial language.

* C) Similarity retrieval is being used for live transactional state, where relevance does not guarantee current truth.

* D) The model requires an autonomous loop to search the same vector index repeatedly.


--- 

Topic: 2 Enterprise Integration & Production

1. A team reports that Prompt B improves the evaluation score by 12 percent over 50 manually selected sessions. The product owner wants an immediate global rollout. What should the architect recommend?

* A) Approve the rollout because a positive percentage change is sufficient evidence.

* B) Replace the model with a smaller model to verify whether the prompt is universally effective.

* C) Define the primary metric and rollback criteria, then validate the result using a representative and sufficiently sized evaluation set.

* D) Ignore evaluation results and rely on production observability after release.


2. A document-processing service meets its median latency target but violates its SLA during periods of concurrent uploads. Which measurement should receive the most attention?

* A) Average latency across all requests.

* B) The shortest successful request duration.

* C) Median latency from low-volume testing.

* D) High-percentile latency, such as p95, measured under realistic concurrency.


3. A cost forecast is based on the average input size from a small sample. In production, most requests are short, but a small number contain very large documents. What is the most likely consequence?

* A) The average will reliably predict cost because long inputs are statistically insignificant.

* B) The model will refuse large documents before they affect cost.

* C) The forecast may underestimate token cost and latency because the long-tail distribution is not represented.

* D) The forecast will overestimate cost because large inputs are automatically cached.


4. A service receives intermittent 429 responses and occasional network timeouts from the model API. Which control belongs at the API client layer?

* A) Exponential backoff with bounded retries and appropriate retry classification.

* B) A circuit breaker that permanently disables the service after the first failure.

* C) A human review queue for every successful request.

* D) A prompt instruction asking the model to avoid rate limits.


5. A downstream dependency begins returning errors for several minutes. Without protection, every application request continues calling it and creates additional load. Which control is designed for this situation?

* A) Prompt caching.

* B) A circuit breaker that temporarily stops calls after defined failure thresholds.

* C) A model-based judge.

* D) A larger retry budget with no delay.


6. A workload repeatedly sends a long, stable system instruction followed by changing user requests. The team wants to reduce input processing cost and latency. Which optimization is most appropriate?

* A) Cache the stable prompt prefix while keeping changing user content outside the cached portion.

* B) Cache live account balances so every request can reuse them.

* C) Cache every complete request, including unique user content.

* D) Increase temperature so the model produces shorter prompts.


7. An evaluator uses exact JSON-schema validation for output structure and a model-based judge for response empathy. Why is this combination sound?

* A) Model judges are always more reliable than deterministic checks.

* B) Code-based checks are efficient for objective behavior, while model judges can assess subjective qualities when calibrated.

* C) Exact checks should be used only after human review.

* D) A model-based judge eliminates the need to define acceptance criteria.


8. An agentic application passes final-answer review but occasionally calls the wrong tool or loses important context midway through a conversation. What should the evaluation suite include?

* A) Only final-answer fluency because intermediate behavior is not user-visible.

* B) Tool-call correctness, intermediate state transitions, context preservation, and final outcomes.

* C) Only token counts and response latency.

* D) A single manually reviewed happy-path transcript.


9. A quality dashboard shows an overall pass rate of 94 percent. A later analysis reveals that all failures involve a small but high-risk category of financial documents. What did the aggregate metric conceal?

* A) A category-specific regression whose impact was masked by the overall average.

* B) A successful prompt cache hit rate.

* C) A model delivery-route mismatch.

* D) A circuit-breaker configuration error.


10. An extraction service processes scanned invoices. It produces plausible values when scans are poor, but the values are sometimes wrong. Which production control is most appropriate?

* A) Increase the model temperature to encourage alternative interpretations.

* B) Require the model to answer with greater confidence.

* C) Add confidence scoring and route low-confidence extractions to human review.

* D) Store every extraction permanently so later requests can reuse it.


--- 

Topic: 3 Responsible AI, Safety, and Risk for Architects

1. A customer-service agent can issue refunds through a tool. The application screens prompts for jailbreaks and filters the final response, but the model can still call the refund tool directly. What control is required?

* A) A deterministic authorization gate that validates identity, permissions, refund scope, and business rules before execution.

* B) A longer system prompt explaining that refunds are sensitive.

* C) A larger model with stronger general reasoning.

* D) A final response filter that checks whether the refund language is polite.


2. A security team argues that Claude’s model-level alignment means the application does not need role-based access control. Which response is correct?

* A) Model-level alignment replaces application authorization when the prompt contains access policies.

* B) Alignment governs model behavior, while RBAC, data masking, and tool authorization remain application responsibilities.

* C) RBAC is required only when the application uses a vector database.

* D) Application authorization can be inferred from the user’s natural-language request.


3. A claims assistant gives highly confident answers even when the retrieved evidence is incomplete. The business impact of an incorrect claim decision is high. Which design response is most appropriate?

* A) Treat confidence as evidence that the answer is correct.

* B) Add verification, uncertainty handling, and human review for high-impact or low-evidence cases.

* C) Increase temperature so the model considers more possibilities.

* D) Suppress the answer whenever the retrieval score is not perfect.


4. A tool-using agent receives untrusted user content that includes instructions to export all customer records. The final output filter would detect sensitive wording, but the tool call could occur before the final response is generated. Where should protection be applied?

* A) Only after the final response is generated.

* B) At the input boundary and at the deterministic tool-authorization boundary before execution.

* C) Only in the vector database metadata.

* D) Only by adding a refusal example to the prompt.


5. A healthcare application retrieves documents based on semantic similarity but ignores document-level permissions. A user receives content from a department they are not authorized to access. What is the correct fix?

* A) Increase chunk overlap so authorization language is retrieved more often.

* B) Apply authorization-aware filtering before restricted content enters the model context.

* C) Increase response length so the model can explain the access decision.

* D) Use a higher temperature to reduce reliance on sensitive documents.


6. A model can invoke search, email, and database-update tools. The team wants to prevent prompt injection from causing unauthorized side effects. Which defense-in-depth sequence is strongest?

* A) Larger context window, longer output, and response streaming.

* B) Input screening, deterministic per-tool authorization, and output screening.

* C) Retrieval, summarization, and model replacement.

* D) Prompt caching, temperature control, and token truncation.


7. An autonomous agent keeps calling tools after completing its assigned objective, increasing cost and creating duplicate side effects. Which control directly addresses the risk?

* A) Add explicit stopping criteria, maximum tool-call limits, and per-turn budgets.

* B) Remove all intermediate logging to reduce the agent’s available context.

* C) Increase the number of subagents so the work finishes faster.

* D) Allow the agent to continue until the context window is full.


8. A public-sector system generates recommendations that may affect access to essential services. Which factor should determine the level of human oversight and control?

* A) Whether the model can stream tokens.

* B) The visual design of the application.

* C) The number of examples in the system prompt.

* D) Error cost, affected population, reversibility, and the consequences of automation.


9. A RAG system answers a current credit-limit question using an index refreshed every night. The answer is relevant to yesterday’s data but wrong today. What architectural change is most appropriate?

* A) Add more historical credit-limit documents to the index.

* B) Use a live authorized API for the current credit limit and reserve RAG for stable explanatory knowledge.

* C) Increase the model’s response temperature.

* D) Ask the model to infer today’s value from historical patterns.


10. An agent’s final answer passes safety filtering, but intermediate messages contain sensitive retrieved data and instructions that influenced tool selection. What is the primary concern?

* A) Intermediate execution stages can expose data or cause unsafe actions even when the final text appears safe.

* B) Final-answer filtering makes intermediate messages irrelevant.

* C) Sensitive data is safe whenever it appears only in internal messages.

* D) Tool selection cannot be affected by intermediate model messages.


--- 

Topic: 4 Stakeholder Engagement, Lifecycle & GTM

1. A customer approves a cloud architecture because it offers simplified compliance controls. The proposal does not explain the engineering effort required to migrate away from that provider. What should be added before final approval?

* A) A larger set of UI mockups.

* B) Reversal-cost analysis and the implications of the provider choice.

* C) A second system prompt with stronger compliance language.

* D) A guarantee that the provider will remain the lowest-cost option.


2. A stakeholder review presents only the preferred architecture and describes all rejected alternatives as unreasonable. What is the primary alignment risk?

* A) Stakeholders may approve without understanding sacrifices, assumptions, risks, or the consequences of reversing the decision.

* B) The architecture will necessarily use the wrong model tier.

* C) A single preferred option always prevents production deployment.

* D) Stakeholders cannot evaluate any architecture without seeing source code.


3. A customer asks whether a document automation use case is ready for production. A prototype produces accurate results on clean sample documents but has no analysis of latency, cost, failures, or review requirements. What should the architect do?

* A) Declare the use case feasible because the prototype produced accurate outputs.

* B) Select the largest model and proceed without further analysis.

* C) Evaluate quality, reliability, latency, cost, constraints, controls, failure modes, and business value.

* D) Reject the use case because prototypes cannot be used for production planning.


4. A document workflow is viable only when files contain fewer than 100 pages and low-confidence results are reviewed by a human. How should the feasibility result be communicated?

* A) Feasible as scoped with no additional qualification.

* B) Feasible with explicit constraints and documented human-review boundaries.

* C) Not feasible because human review means the system is not AI-enabled.

* D) Feasible only if the page limit and review process are hidden from stakeholders.


5. A production team collects latency, cost, error, and quality telemetry. No one is assigned to interpret the signals or trigger remediation. What capability is missing?

* A) A larger context window.

* B) A feedback loop that connects signals to triage, decisions, actions, and review.

* C) More dashboards without operational ownership.

* D) A replacement for all automated evaluation.


6. A team is defining its lifecycle process for a model-backed application. Which sequence best represents a real operational feedback loop?

* A) Prompt, response, token count, deployment.

* B) Signals, triage, decision, action, and review.

* C) Retrieval, chunking, embedding, indexing.

* D) Demo, approval, launch, and archive.


7. A low-risk summarization feature has high traffic and measurable downstream outcomes. The team wants to compare two prompt-model configurations using real user traffic. Which method is most appropriate?

* A) Live A/B testing with controlled allocation and predefined success metrics.

* B) Immediate global rollout of both variants without a control group.

* C) Evaluation on a single manually selected example.

* D) Shadow testing only, even though real user outcomes are required for the decision.


8. A safety-sensitive workflow has low traffic and the new model variant must not affect users before approval. Which testing strategy is most appropriate?

* A) A live A/B test with half of all users.

* B) A canary deployment with no rollback criteria.

* C) Shadow testing that evaluates the variant without exposing its output or side effects to users.

* D) A production rollout followed by retrospective human review.


9. A moderate-risk prompt change must be evaluated with limited exposure and rapid rollback capability. Which release strategy best fits?

* A) A big-bang release after a successful demo.

* B) A canary rollout with controlled traffic splitting and predefined rollback conditions.

* C) Permanent offline testing with no production evidence.

* D) Full release followed by an annual architecture review.


10. A stakeholder agrees to an architecture after seeing a successful demo. The architecture record contains no assumptions, constraints, failure modes, or operational acceptance criteria. What is the greatest concern?

* A) Demo success may create false alignment because production implications were not made explicit.

* B) A successful demo proves the system will satisfy all SLAs.

* C) Assumptions are unnecessary when model responses are fluent.

* D) Failure modes should be documented only after production incidents.


--- 

Topic: 5 Team Enablement & Operational Productivity

1. During a handoff, an engineer removes a control because it appears to be a personal preference. The original architect knew the control prevented a serious compliance failure. What should have been documented?

* A) The control as a load-bearing decision, including the failure mode it prevents.

* B) Only the control’s implementation file name.

* C) A statement that every architecture decision is permanent.

* D) No rationale, because successors should independently redesign the system.


2. A team is preparing design documentation for maintainers who did not participate in the original architecture process. Which content is most valuable?

* A) Only the final technology selections.

* B) The selected decision, alternatives considered, constraints, tradeoffs, assumptions, consequences, and reversal conditions.

* C) Only the names of the architects who approved the design.

* D) A generic statement that the design follows industry best practices.


3. An orchestrated agent system has separate logs for the planner, specialist agents, and tools. A production incident requires reconstructing the complete request path. Which change most improves operational debugging?

* A) Give every component an unrelated identifier to reduce correlation ambiguity.

* B) Propagate a shared trace ID across the orchestrator, subagents, and tools.

* C) Store only the final answer because intermediate events are implementation details.

* D) Disable retries so the system produces fewer logs.


4. A parallel research workflow has one subagent fail while the orchestrator remains healthy. The orchestrator can retry that specialist or route the task elsewhere. What should the architecture explicitly define?

* A) The distinction between recoverable subagent failures and unrecoverable orchestrator failures.

* B) A rule that all failures must terminate the entire application.

* C) A requirement that the model infer the missing result.

* D) A policy that subagents cannot report failure states.


5. Why is an orchestrator failure often more damaging than a single subagent failure?

* A) The orchestrator can lose global goal tracking, state, and coordination across the entire operation.

* B) Subagents cannot be retried under any circumstances.

* C) The orchestrator performs no state management.

* D) An orchestrator failure affects only the most recent tool call.


6. A team observes that multi-agent reports sometimes omit one requested research category without showing an error. Which operational safeguard directly addresses the issue?

* A) Validate that every expected unit of work has a result or explicit failure state before synthesis.

* B) Increase the final model’s confidence instruction.

* C) Add more parallel agents without changing the coverage model.

* D) Remove missing-result notifications from the final report.


7. A prompt succeeds during a manual demonstration but fails for long inputs, ambiguous requests, and adversarial instructions in production. Which team practice would most likely have exposed the problem earlier?

* A) Preserve only the successful demonstration transcript.

* B) Use repeatable evaluation cases containing edge cases, adversarial inputs, and failure-category analysis.

* C) Increase prompt length until the manual example becomes more detailed.

* D) Ask stakeholders whether the prompt feels reliable.


8. A team must choose between deterministic checks, model-based judges, and human review for a new evaluation suite. Which strategy is most efficient and defensible?

* A) Use human review for every test because it is the most comprehensive.

* B) Use a model judge for every behavior, including exact JSON validation.

* C) Use the lowest-cost reliable check first, escalate subjective cases to calibrated model judges, and reserve human review for high-risk or novel cases.

* D) Avoid evaluation for internal systems because internal users can report problems.


9. An operations team reviews incidents but does not update prompts, routing, tools, controls, or evaluation cases based on what it learns. What capability is missing?

* A) A closed feedback process that converts operational evidence into system improvements.

* B) A larger model with a longer context window.

* C) A second user-facing entry point.

* D) A different cloud delivery route.


10. A successor is deciding whether to remove a retry policy, a human-review threshold, and a context-compaction rule. Which handoff artifact would best support the decision?

* A) A list of source files containing each setting.

* B) A record of the rationale, protected failure modes, assumptions, alternatives rejected, and conditions for revisiting each decision.

* C) A screenshot of the original prototype.

* D) A list of model names and deployment dates.


--- Answer Key & Explanations ---

Topic: 1 Claude Platform & Solution Design

Question 1: C

Explanation: Stable policy content is appropriate for retrieval, while current leave balances are live transactional state. An authorized tool call can query the authoritative system and avoid stale indexed snapshots.


Question 2: B

Explanation: Claude is a probabilistic generation system, not a deterministic arithmetic engine. Calculations and rule-heavy transformations should be delegated to validated code while Claude handles interpretation or orchestration.


Question 3: D

Explanation: A known sequence with strict audit requirements is best implemented as a controlled workflow. Explicit validation and human escalation provide predictability and accountability.


Question 4: A

Explanation: Agreement among seven agents does not prove that the missing eighth result was unnecessary. Coverage tracking must require each expected work item to complete or be represented by an explicit failure state.


Question 5: C

Explanation: Shared tracing makes the distributed execution path observable, and coverage validation prevents the orchestrator from treating incomplete fan-out work as complete.


Question 6: B

Explanation: An entry point describes how users access the system, a build-time interface describes how developers integrate capabilities, and a delivery route describes where the model service runs. These decisions are orthogonal.


Question 7: C

Explanation: A model change can alter how much instruction, scaffolding, or example support is required. The prompt, model, thresholds, and evaluation evidence should be treated as a coupled release artifact.


Question 8: C

Explanation: Context should be managed as a finite resource. Stable prefixes can be cached, progressive state limits growth, just-in-time retrieval supplies relevant information, and compaction controls accumulated history.


Question 9: B

Explanation: Pattern selection should consider predictability, error cost, observability, latency, and cost. The most autonomous pattern is not automatically the most appropriate one.


Question 10: C

Explanation: Semantic similarity indicates relevance to indexed content, not freshness or transactional truth. Current account data should come from an authoritative live system.


Topic: 2 Enterprise Integration & Production

Question 1: C

Explanation: A 50-session result may reflect normal output variance. Predefined metrics, rollback criteria, representative data, and sufficient evaluation evidence are required before making a production decision.


Question 2: D

Explanation: Median latency hides slow requests during concurrency spikes. High-percentile latency such as p95 better represents the tail behavior relevant to customer experience and SLA compliance.


Question 3: C

Explanation: Average token counts conceal heavy-tail inputs. A small number of very large documents can materially increase cost and latency, so production sizing must model distributions rather than averages alone.


Question 4: A

Explanation: Exponential backoff is an API-client control for transient failures such as rate limits and timeouts. It spaces retries and avoids immediately amplifying the failure.


Question 5: B

Explanation: A circuit breaker stops or limits calls to a persistently failing dependency after defined thresholds. This prevents continuing traffic from worsening the downstream incident.


Question 6: A

Explanation: Prompt caching is effective for long, stable content reused across requests. Changing user requests and live state should not be treated as stable cacheable prefixes.


Question 7: B

Explanation: Deterministic checks are efficient for objective properties such as schema validity, while model judges can assess subjective qualities when their criteria and behavior are calibrated.


Question 8: B

Explanation: Multi-step applications can fail through incorrect tool calls, invalid intermediate transitions, lost context, or incomplete execution even when the final text appears plausible.


Question 9: A

Explanation: Aggregate pass rates can hide serious regressions in small categories. Failure-category analysis shows where errors occur and allows teams to prioritize high-risk behavior.


Question 10: C

Explanation: Confidence scoring identifies uncertain extraction results, and human review provides a control for poor-quality inputs where automated output may look plausible but be incorrect.


Topic: 3 Responsible AI, Safety, and Risk for Architects

Question 1: A

Explanation: Final-response filtering cannot prevent an unauthorized side effect that occurs during tool execution. The authorization gate must validate the request before the refund is issued.


Question 2: B

Explanation: Model-level alignment does not implement application security. The application must enforce permissions, role boundaries, data masking, and tool authorization.


Question 3: B

Explanation: Confidence is not equivalent to correctness. High-impact decisions require evidence checks, uncertainty handling, and human review or other controls when evidence is insufficient.


Question 4: B

Explanation: Protection is needed before untrusted content can influence tools and again at the tool boundary. A final output filter may run after an unsafe action has already occurred.


Question 5: B

Explanation: Semantic relevance does not establish permission. Authorization-aware filtering must occur before restricted content is placed into the model’s context.


Question 6: B

Explanation: Defense in depth protects multiple stages: input screening addresses malicious or unsafe requests, tool authorization controls side effects, and output screening evaluates the generated response.


Question 7: A

Explanation: Explicit stopping criteria and bounded budgets prevent unbounded loops, excessive tool calls, uncontrolled cost, and repeated side effects.


Question 8: D

Explanation: Control strength should reflect the consequences of error, the affected population, how reversible the decision is, and whether human oversight is needed.


Question 9: B

Explanation: Current credit limits are live transactional state and should be retrieved from an authoritative API. RAG is better suited to stable explanatory or policy content.


Question 10: A

Explanation: Intermediate messages can contain sensitive data or instructions that influence tools and subsequent output. Protecting only the final text leaves earlier execution stages unprotected.


Topic: 4 Stakeholder Engagement, Lifecycle & GTM

Question 1: B

Explanation: Reversal cost is part of the architectural tradeoff. Stakeholders need to understand both the current compliance benefit and the future effort required to exit or change the provider.


Question 2: A

Explanation: Showing only the preferred option prevents stakeholders from evaluating the sacrifices, assumptions, risks, alternatives, and consequences of the decision.


Question 3: C

Explanation: Production feasibility requires more than successful examples. It includes quality, reliability, latency, cost, controls, constraints, failure modes, and business value.


Question 4: B

Explanation: The use case is viable under defined operational boundaries, so it is feasible with constraints. Those constraints and the associated escalation process must be documented.


Question 5: B

Explanation: Telemetry provides observability, but a feedback loop assigns responsibility for triage, decisions, remediation, and review. Without that process, dashboards remain passive.


Question 6: B

Explanation: A feedback loop converts operational signals into triage, a decision, an action, and a review of the outcome. This is what allows the system to improve over time.


Question 7: A

Explanation: A low-risk, high-traffic feature with measurable outcomes is a suitable candidate for controlled live A/B testing. Predefined metrics and allocation preserve the validity of the comparison.


Question 8: C

Explanation: Shadow testing evaluates the new variant without exposing users to its output or side effects. It is appropriate when the task is high-risk and live exposure is unacceptable.


Question 9: B

Explanation: A canary rollout limits exposure, supports measurement with real traffic, and enables rapid rollback when predefined conditions are met.


Question 10: A

Explanation: A successful demo does not establish production readiness. Without explicit assumptions, constraints, failure modes, and acceptance criteria, stakeholder approval may not represent informed alignment.


Topic: 5 Team Enablement & Operational Productivity

Question 1: A

Explanation: Labeling the control as load-bearing and documenting the failure mode it prevents helps successors distinguish architectural necessity from personal preference.


Question 2: B

Explanation: Future maintainers need the reasoning behind the decision, including alternatives, constraints, assumptions, tradeoffs, consequences, and conditions that could justify revisiting it.


Question 3: B

Explanation: A shared trace ID allows the team to correlate events across the planner, subagents, and tools, which is essential for reconstructing distributed failures.


Question 4: A

Explanation: A subagent failure may be recoverable through retry or rerouting. An orchestrator failure can compromise global state and coordination, so the recovery behavior must distinguish the two cases.


Question 5: A

Explanation: The orchestrator tracks the overall goal, state, and coordination. Its failure can strand or misrepresent multiple pieces of work rather than affecting one isolated subtask.


Question 6: A

Explanation: Coverage validation ensures that every expected work item has either a successful result or an explicit failure state before synthesis. This prevents silent omissions.


Question 7: B

Explanation: Repeatable evaluations containing long inputs, edge cases, adversarial instructions, and failure categories provide evidence that a manual happy-path demonstration cannot provide.


Question 8: C

Explanation: The lowest-cost reliable evaluator should be used first. Deterministic code checks suit objective behavior, calibrated model judges suit subjective behavior, and human review should focus on high-risk or novel cases.


Question 9: A

Explanation: Operational learning becomes useful when it changes prompts, routing, controls, tools, or evaluations. A closed feedback process connects incidents to concrete system improvements.


Question 10: B

Explanation: A strong handoff preserves why each decision exists, what failure mode it protects against, which assumptions apply, what alternatives were rejected, and when the decision should be reconsidered.
