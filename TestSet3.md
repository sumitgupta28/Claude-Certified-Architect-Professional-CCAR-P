
--- QUIZ ---

Topic: 1 Claude Platform & Solution Design

1. An enterprise assistant must answer questions from stable policy documents and provide current inventory levels. Which architecture best separates the two data-access patterns?

* A) Use vector retrieval for both policies and inventory snapshots.

* B) Place both sources in the system prompt and refresh the prompt periodically.

* C) Use retrieval for stable policies and authorized transactional tool calls for inventory levels.

* D) Use a larger context window so the model can reason over all historical inventory data.


2. A team proposes replacing a deterministic tax calculation service with a prompt instructing Claude to calculate taxes accurately. What is the primary architectural objection?

* A) Probabilistic text generation is not a substitute for deterministic computation and may produce plausible but inconsistent results.

* B) Claude cannot process numerical values unless they are retrieved from a vector database.

* C) Tax calculations require an autonomous agent rather than an augmented LLM call.

* D) A prompt cannot contain instructions about compliance-sensitive calculations.


3. A process has fixed steps, limited branching, strong audit requirements, and costly errors. Which pattern should an architect select first?

* A) An unrestricted autonomous agent.

* B) A deterministic workflow with explicit step-level validation.

* C) A multi-agent debate with independent final answers.

* D) A single prompt with a request to reason through every possible branch.


4. An orchestrator launches ten parallel agents and receives nine responses. The nine responses agree, so the orchestrator produces a final answer without mentioning the missing result. Which failure has occurred?

* A) Prompt caching failure.

* B) Model-tier incompatibility.

* C) Context-window overflow.

* D) Fan-out coverage loss combined with synthesis without completeness validation.


5. Which mitigation is most appropriate when an orchestrator must combine results from multiple subagents?

* A) Add a shared trace identifier, record expected coverage, and validate completeness before synthesis.

* B) Increase temperature so the orchestrator can infer missing results.

* C) Retry the entire system indefinitely whenever any subagent fails.

* D) Remove intermediate state so the orchestrator has fewer decisions to track.


6. Which statement correctly separates Claude platform architecture layers?

* A) The SDK is an entry point, Claude.ai is a delivery route, and Bedrock is a build-time interface.

* B) Claude Code is a delivery route, MCP is a model tier, and Vertex AI is an entry point.

* C) A custom web application can be an entry point, an SDK or MCP can be a build-time interface, and Bedrock can be a delivery route.

* D) Choosing Bedrock automatically determines whether the application must use Claude Code.


7. A team wants to reduce costs by moving from a capable model to a smaller model while keeping the exact same prompt and acceptance thresholds. What is the most important concern?

* A) Smaller models cannot use retrieval.

* B) Prompt-model pairings can behave differently, so the prompt and thresholds must be reevaluated with the new model.

* C) Model changes affect only latency and never response quality.

* D) A model downgrade automatically invalidates every tool definition.


8. A long-running conversation includes stable instructions, recent dialogue, intermediate results, and occasional knowledge lookups. Which context strategy is most robust?

* A) Include the entire conversation and all available documents in every request.

* B) Design permanently against the maximum context capacity.

* C) Use stable cacheable prefixes, progressive state, just-in-time retrieval, and periodic compaction.

* D) Increase response temperature to compensate for growing context.


9. An architect must decide whether a task should use an augmented call, workflow, or agent. Which set of criteria provides the strongest decision framework?

* A) Provider popularity, prompt length, and number of available models.

* B) User interface style, programming language, and database vendor.

* C) Number of engineers, deployment region, and brand requirements.

* D) Predictability, error cost, observability, latency, and operational cost.


10. A retrieval system is returning highly similar documents that contain outdated account information. The generated answers are confident but incorrect. What is the root architectural issue?

* A) Similarity retrieval is being used for live transactional state, where similarity does not guarantee truth.

* B) The model needs more few-shot examples before using retrieval.

* C) The system requires an agent loop to search the same index repeatedly.

* D) The context window is too small to contain the outdated documents.


--- 

Topic: 2 Enterprise Integration & Production

1. A team reports that a new prompt improved quality by 10 percent over 50 sessions. What should happen before production approval?

* A) Deploy globally and use post-release dashboards to confirm the result.

* B) Replace the model with a cheaper tier to verify that the improvement is general.

* C) Define the primary metric and rollback criteria, then run a sufficiently representative evaluation.

* D) Approve the prompt because any positive result is meaningful.


2. A production application has acceptable average latency but frequent customer complaints during peak traffic. Which measurement is most relevant?

* A) Median latency only.

* B) p95 or another high-percentile latency measure under realistic concurrency.

* C) Average prompt length from the smallest requests.

* D) The number of successful requests without considering request duration.


3. A cost model uses only average input tokens, but production usage includes occasional very large documents. What risk does this create?

* A) It will overestimate costs because large inputs are always cached.

* B) It will underestimate long-tail usage and may materially understate cost and latency.

* C) It will make model evaluation impossible.

* D) It will prevent the use of output validation.


4. Which reliability control belongs closest to the API client layer?

* A) Exponential backoff for transient rate limits and timeouts.

* B) Business-level human review for low-confidence documents.

* C) Final synthesis coverage validation.

* D) Stakeholder approval of model-selection decisions.


5. Which statement best distinguishes a circuit breaker from exponential backoff?

* A) A circuit breaker retries every failed request immediately, while backoff disables the service.

* B) Backoff handles authorization, while a circuit breaker handles prompt quality.

* C) A circuit breaker protects the system by temporarily stopping calls to a failing dependency, while backoff spaces retries for transient failures.

* D) They are interchangeable names for the same API-client behavior.


6. A team wants to use prompt caching to reduce cost. Which workload is the strongest candidate?

* A) A frequently changing user message that is unique on every request.

* B) A short-lived piece of live inventory state.

* C) A stable, long system prompt prefix reused across many requests.

* D) A tool response that must always reflect the latest transactional state.


7. An evaluator uses a model-based judge to score nuanced response quality. Which practice is most important?

* A) Use the judge without calibration because model judges are deterministic.

* B) Replace all code-based checks with the model judge.

* C) Define the evaluation target and compare judge behavior against suitable human or reference judgments.

* D) Measure only aggregate scores and ignore individual failure categories.


8. A team evaluates an agent only by checking its final response. Why is this insufficient for a multi-step application?

* A) Intermediate tool calls, reasoning steps, failures, and context preservation can produce important hidden defects.

* B) Final responses are always less important than token counts.

* C) Agents cannot be evaluated unless they are converted into single-turn prompts.

* D) Multi-step systems do not require acceptance criteria.


9. A production team wants to classify common failures instead of relying only on an overall pass rate. What is the primary benefit?

* A) It eliminates the need for a golden dataset.

* B) It can reveal category-specific regressions that an aggregate score may hide.

* C) It guarantees that every model response is deterministic.

* D) It removes the need for human review in high-risk cases.


10. A document-processing pipeline extracts fields from poor-quality scans and sometimes produces plausible but incorrect values. Which control is most appropriate?

* A) Increase the temperature to make extraction more flexible.

* B) Enforce confidence scoring and route low-confidence extractions to human review.

* C) Cache the extracted values permanently.

* D) Replace all field extraction with unrestricted agent planning.


--- 

Topic: 3 Responsible AI, Safety, and Risk for Architects

1. An application performs input screening and final output filtering, but the model can invoke a tool that changes customer records. Which control is still required?

* A) A deterministic authorization gate at the tool boundary.

* B) A larger language model with more safety training.

* C) A longer context window containing prior approvals.

* D) A second output filter after the record has been changed.


2. Which statement best describes the relationship between Constitutional AI and application-layer security?

* A) Constitutional AI replaces RBAC because the model can infer permissions.

* B) Application-layer authorization is unnecessary when the system prompt states the policy.

* C) Constitutional AI guides model-level behavior, while RBAC, tool authorization, and data masking remain application responsibilities.

* D) Application security controls are needed only for retrieval systems, not tool-using agents.


3. A model gives a confident answer despite having weak evidence. Which architectural principle should guide the response?

* A) Confidence should be treated as proof of correctness.

* B) The system should expose uncertainty and use verification or human review where the error cost is high.

* C) Increasing the response temperature will make uncertainty measurable.

* D) The system should suppress all explanations to avoid user concern.


4. A team relies only on a post-generation filter to prevent harmful actions. Why is this defense incomplete?

* A) Post-generation filters cannot protect tool calls, intermediate actions, or side effects that occur before the final text is produced.

* B) Post-generation filters are useful only for latency measurement.

* C) Tool calls are always safe because they are generated by the model.

* D) Input screening creates more risk than it prevents.


5. Which sequence best represents defense in depth for a tool-using Claude application?

* A) Output generation, model replacement, prompt caching.

* B) Retrieval, summarization, output generation.

* C) Input screening, deterministic tool authorization, and output screening.

* D) Temperature adjustment, context expansion, and response truncation.


6. An application retrieves confidential documents based only on semantic similarity. What additional architectural control is necessary?

* A) Authorization-aware filtering before the model receives the retrieved content.

* B) A larger embedding model with no metadata.

* C) A higher temperature to avoid over-retrieval.

* D) A longer output limit so the model can explain access decisions.


7. A safety review discovers that an agent can continue calling tools without a practical stopping condition. Which control directly addresses this risk?

* A) Remove all observability to reduce system complexity.

* B) Enforce explicit stopping criteria, per-turn token budgets, and maximum tool-call limits.

* C) Increase the number of parallel subagents.

* D) Move the entire conversation into a static system prompt.


8. An organization must decide whether to permit a high-impact automated recommendation. Which factor should most influence the required control strength?

* A) The visual design of the user interface.

* B) The number of prompt tokens used.

* C) The potential error cost, affected population, reversibility, and need for human oversight.

* D) Whether the model can produce a response in streaming mode.


9. A RAG system answers a current balance inquiry using yesterday's indexed database snapshot. The answer is semantically relevant but wrong. Which control best prevents recurrence?

* A) Route current balances to a live transactional API and reserve RAG for stable knowledge.

* B) Add more historical balance snapshots to the vector index.

* C) Increase chunk overlap in the index.

* D) Ask the model to be more confident when the retrieved text is similar.


10. A safety architecture protects only the final user-facing response but does not inspect intermediate agent messages. What is the primary risk?

* A) Intermediate steps may contain sensitive data or unsafe instructions that influence tools and later outputs.

* B) The final response will always become shorter.

* C) The model will stop using retrieval.

* D) The system will lose the ability to stream responses.


--- 

Topic: 4 Stakeholder Engagement, Lifecycle & GTM

1. A stakeholder approves a cloud delivery route because it simplifies current compliance. The decision record does not mention the effort required to migrate away later. What is missing?

* A) A larger prompt template.

* B) Reversal-cost analysis as part of the architectural tradeoff.

* C) A second model-based evaluator.

* D) A different user interface entry point.


2. Which presentation most effectively supports informed stakeholder alignment?

* A) Present only the selected option and omit rejected alternatives.

* B) Present benefits, sacrifices, assumptions, risks, and the cost of reversing the decision.

* C) Present technical implementation details without business consequences.

* D) Present the option with the lowest initial cost as the only viable choice.


3. A customer asks whether a use case is feasible for production. Which assessment is most complete?

* A) Determine only whether the model can produce a convincing demo.

* B) Compare only the average token cost with the initial budget.

* C) Evaluate output quality, reliability, latency, cost, controls, constraints, and business value.

* D) Select the largest available model and treat the use case as feasible.


4. A use case is viable only if documents remain below a fixed page count and low-confidence extractions receive human review. How should the result be classified?

* A) Feasible as scoped without constraints.

* B) Feasible with explicit constraints and documented failure modes.

* C) Not feasible because any human review invalidates an AI system.

* D) Feasible only after removing the document pipeline.


5. A team presents detailed dashboards but has no owner for responding to quality degradation. What is the principal lifecycle gap?

* A) Observability exists, but the feedback loop and accountability for action are missing.

* B) The system needs more raw telemetry before anyone can act.

* C) Dashboards automatically create a remediation process.

* D) The model must be replaced before operational ownership can be assigned.


6. Which sequence best represents a production feedback loop?

* A) Prompt, model, token count, response.

* B) Signals, triage, decision, action, and review.

* C) Retrieval, embedding, chunking, indexing.

* D) Demo, approval, launch, abandonment.


7. A product team wants to compare two prompt-model configurations for a low-risk, high-traffic task with measurable downstream outcomes. Which experiment is most suitable?

* A) Live A/B testing with controlled traffic allocation and predefined metrics.

* B) No evaluation because high traffic makes results self-evident.

* C) A private review of one example from each configuration.

* D) A permanent full rollout of both configurations without a control group.


8. A high-risk task has low traffic, and exposing users to an unvalidated variant could create harm. Which evaluation approach is most appropriate?

* A) Immediate live A/B testing.

* B) Shadow testing against real or representative inputs without exposing users to the new result.

* C) Randomly assign all users to the new variant.

* D) Compare only model pricing.


9. A moderate-risk change needs gradual exposure and rapid rollback. Which rollout pattern is most appropriate?

* A) Big-bang deployment.

* B) Canary rollout with controlled traffic splitting.

* C) Permanent offline evaluation only.

* D) Disable monitoring until the rollout is complete.


10. A stakeholder agrees to an architecture after seeing a successful demo, but the team has not documented assumptions or failure modes. What is the greatest concern?

* A) Demo success may create false alignment because the stakeholder has not evaluated production constraints and reversal implications.

* B) Successful demos eliminate the need for evaluation gates.

* C) Assumptions are unnecessary when a model produces fluent answers.

* D) Failure modes should be documented only after the first incident.


--- 

Topic: 5 Team Enablement & Operational Productivity

1. During an architecture handoff, a successor removes a control because it appears to be a personal preference. The original architect knew it prevented a serious compliance failure. Which documentation practice would have helped?

* A) Record only the technology names and version numbers.

* B) Mark the control as load-bearing and document the failure mode it prevents.

* C) Avoid documenting rationale so future engineers can make independent decisions.

* D) Classify every decision as immutable regardless of its importance.


2. Which information is most valuable in a design rationale record?

* A) Only the final implementation choice.

* B) The decision, alternatives considered, constraints, tradeoffs, assumptions, and consequences of reversal.

* C) Only the names of the reviewers.

* D) A general statement that the design follows best practices.


3. A team is adopting an agentic workflow. Which operational practice most improves debuggability across subagents?

* A) Use independent identifiers that cannot be correlated.

* B) Propagate a shared trace identifier through the orchestrator, tools, and subagents.

* C) Store only the final answer and discard intermediate events.

* D) Disable retries so no duplicate traces are created.


4. A subagent fails during a parallel task, but the orchestrator continues. What should the team distinguish explicitly?

* A) Recoverable subagent failure from unrecoverable orchestrator failure.

* B) User-interface failure from font-rendering failure.

* C) Prompt length from screen resolution.

* D) Retrieval ranking from model temperature.


5. Why is an orchestrator failure generally more damaging than an individual subagent failure?

* A) An orchestrator failure can lose goal tracking, state, and coordination for the entire operation.

* B) An orchestrator failure affects only one isolated document.

* C) Subagents cannot be retried, while orchestrators can always be restarted without state loss.

* D) Orchestrators never require checkpointing.


6. A team wants to reduce silent omissions in a multi-agent workflow. Which operational check is most effective?

* A) Validate that every expected unit of work has a recorded result before final synthesis.

* B) Ask the final model to sound more certain.

* C) Increase the number of agents without changing orchestration logic.

* D) Remove failure messages from the final output.


7. A developer reports that a prompt worked in a manual demonstration but fails intermittently in production. Which team practice is most likely to expose the issue before release?

* A) Store only the successful demonstration transcript.

* B) Use repeatable evaluation cases, edge cases, adversarial inputs, and failure-category analysis.

* C) Increase the prompt's length until failures disappear.

* D) Replace all evaluation with stakeholder intuition.


8. A team is unsure whether to use a model judge, deterministic code check, or human review. Which ordering is generally most efficient?

* A) Human review for every case, followed by model judging if time remains.

* B) Model judging for every behavior, even when exact checks are possible.

* C) Use the lowest-cost reliable check first, escalate to model judges for subjective behavior, and reserve human review for high-risk or novel cases.

* D) Use no evaluation when the system is not customer-facing.


9. An operational team receives quality telemetry but never revisits prompts, routing, or controls after incidents. What capability is missing?

* A) A closed feedback process that turns operational evidence into system improvements.

* B) A larger model context window.

* C) A second entry point for developers.

* D) A new delivery route independent of the incident type.


10. Which handoff artifact best preserves architectural intent for a future maintainer?

* A) A list of files changed without explaining why.

* B) A record of load-bearing decisions, protected failure modes, assumptions, alternatives rejected, and conditions that would justify revisiting the decision.

* C) A screenshot of the original demo.

* D) A list of model names without evaluation results.


--- Answer Key & Explanations ---

Topic: 1 Claude Platform & Solution Design

Question 1: C

Explanation: Stable policies are suitable for retrieval, while current inventory levels require live transactional access. An authorized tool call avoids returning stale vectorized snapshots as if they were current truth.


Question 2: A

Explanation: Claude generates probabilistic continuations and should not be treated as a deterministic calculation engine. Deterministic code or a specialized service should handle tax computation.


Question 3: B

Explanation: A deterministic workflow matches fixed steps, bounded branching, and auditability. An autonomous agent would introduce unnecessary non-determinism and a larger operational liability surface.


Question 4: D

Explanation: The orchestrator has lost coverage of one expected subtask and has synthesized without verifying completeness. Agreement among the remaining agents does not prove that the missing work was unnecessary.


Question 5: A

Explanation: Shared tracing and explicit coverage tracking make subagent failures visible. A synthesis gate prevents the orchestrator from presenting incomplete work as complete.


Question 6: C

Explanation: Entry point, build-time interface, and delivery route are separate architectural decisions. A custom application can be the entry point, SDK or MCP can support implementation, and Bedrock can provide the delivery route.


Question 7: B

Explanation: Prompt behavior depends on model capability. A prompt optimized for a larger model may require additional examples or clearer scaffolding for a smaller model, so the complete prompt-model pair must be reevaluated.


Question 8: C

Explanation: Context is a finite resource. Stable prefixes can be cached, progressive state limits token growth, just-in-time retrieval avoids unnecessary content, and compaction prevents uncontrolled accumulation.


Question 9: D

Explanation: Pattern selection should consider predictability, error cost, observability, latency, and cost. These dimensions determine whether additional autonomy is justified.


Question 10: A

Explanation: Vector similarity measures relevance to indexed content, not whether the content reflects current transactional state. Live state should be obtained from the authoritative operational system.


Topic: 2 Enterprise Integration & Production

Question 1: C

Explanation: A small sample can produce a false improvement due to output variance. Predefined metrics, rollback conditions, representative data, and sufficient evaluation evidence are needed before release.


Question 2: B

Explanation: Average and median latency can hide severe behavior during load spikes. High-percentile measurements such as p95 better represent the experience of slower requests and support meaningful SLA analysis.


Question 3: B

Explanation: Averages hide heavy-tail input behavior. Occasional large documents can dominate token cost and latency, so production sizing must model distributions and long-tail scenarios.


Question 4: A

Explanation: Exponential backoff belongs at the API client boundary and spaces retries for transient failures such as rate limits and timeouts.


Question 5: C

Explanation: Backoff moderates retries for transient failures, while a circuit breaker temporarily stops calls to a dependency that is failing persistently. They protect different failure behaviors and can be used together.


Question 6: C

Explanation: Prompt caching is most valuable for long, stable prefixes reused across requests. Unique, changing, or live transactional content is a poor caching target.


Question 7: C

Explanation: Model-based judges require a defined evaluation target and calibration against appropriate references or human judgments. Without calibration, judge scores may be inconsistent or misleading.


Question 8: A

Explanation: Multi-step systems can fail through incorrect tool calls, lost context, invalid intermediate decisions, or incomplete execution even when the final response appears plausible. Evaluation must inspect the relevant process behavior.


Question 9: B

Explanation: Aggregate pass rates can hide regressions in specific categories. Failure-mode analysis reveals whether a system is degrading for particular inputs, risk classes, or workflow stages.


Question 10: B

Explanation: Confidence scoring identifies uncertain extractions, and human review provides a control for poor-quality inputs where an automated result may appear plausible but be wrong.


Topic: 3 Responsible AI, Safety, and Risk for Architects

Question 1: A

Explanation: A final response filter cannot authorize a side effect. Tool calls require deterministic authorization before execution, including checks of identity, permission, scope, and requested operation.


Question 2: C

Explanation: Model-level alignment does not implement application security. RBAC, data masking, authorization, and tool permissions must be enforced by the application architecture.


Question 3: B

Explanation: Model confidence is not proof of correctness. Systems should expose or assess uncertainty and apply verification or human review when the consequences of an error are significant.


Question 4: A

Explanation: A post-generation filter may occur after an unsafe tool call or intermediate action has already happened. Protection is required at input, tool, and output boundaries.


Question 5: C

Explanation: Defense in depth combines input screening, deterministic tool authorization, and output screening. Each boundary addresses a different part of the request and execution lifecycle.


Question 6: A

Explanation: Semantic relevance does not establish authorization. Retrieved content must be filtered according to the user's permissions before it is included in the model context.


Question 7: B

Explanation: Per-turn budgets, maximum tool-call limits, and explicit stopping criteria constrain unbounded loops and help control cost, latency, and side effects.


Question 8: C

Explanation: High-impact decisions require stronger controls based on error cost, affected users, reversibility, and the need for human oversight. Interface or streaming choices do not determine safety requirements.


Question 9: A

Explanation: Current balances are live transactional state and should come from an authoritative operational API. RAG should support stable knowledge rather than changing account state.


Question 10: A

Explanation: Intermediate agent content can contain sensitive data or instructions that influence tools and later responses. Protecting only the final text leaves earlier execution stages exposed.


Topic: 4 Stakeholder Engagement, Lifecycle & GTM

Question 1: B

Explanation: Reversal cost describes the effort and constraints involved in changing a decision later. Omitting it prevents stakeholders from evaluating the full tradeoff.


Question 2: B

Explanation: Informed alignment requires stakeholders to understand benefits, sacrifices, assumptions, risks, and the consequences of reversing the decision rather than seeing only the preferred option.


Question 3: C

Explanation: Production feasibility includes quality, reliability, latency, cost, controls, constraints, failure modes, and business value. A successful demo addresses only a small part of that assessment.


Question 4: B

Explanation: The use case is viable under explicit operational boundaries, so it is feasible with constraints. Those constraints and their associated failure modes must be documented as part of the production design.


Question 5: A

Explanation: Dashboards provide observability, but a feedback loop assigns responsibility for triage, decision-making, action, and review. Telemetry alone does not cause remediation.


Question 6: B

Explanation: A feedback loop turns raw signals into operational action through triage, decisions, remediation, and review. Without these stages, observability remains passive.


Question 7: A

Explanation: Live A/B testing is appropriate when traffic is high, risk is manageable, and downstream outcomes can be measured. Controlled allocation and predefined metrics preserve the validity of the comparison.


Question 8: B

Explanation: Shadow testing evaluates the alternative without exposing users to its output or side effects. This is appropriate for high-risk or low-traffic scenarios where live exposure is undesirable.


Question 9: B

Explanation: A canary rollout limits exposure and supports gradual evaluation and rollback. It is more controlled than a big-bang deployment while still producing real operational evidence.


Question 10: A

Explanation: A successful demonstration does not establish production feasibility. Without assumptions, failure modes, and constraints, stakeholders may agree without understanding the actual risks or cost of reversal.


Topic: 5 Team Enablement & Operational Productivity

Question 1: B

Explanation: Marking a decision as load-bearing and documenting the failure mode it prevents helps successors distinguish necessary controls from personal preferences.


Question 2: B

Explanation: Design rationale is useful when it captures the decision context, alternatives, constraints, tradeoffs, assumptions, consequences, and conditions that might justify revisiting the decision.


Question 3: B

Explanation: A shared trace identifier allows events across the orchestrator, subagents, and tools to be correlated. This makes failures, retries, omissions, and latency easier to diagnose.


Question 4: A

Explanation: Subagent failures may be recoverable through retry, rerouting, or explicit omission handling. Orchestrator failures can compromise goal tracking and coordination for the complete operation, so the distinction must be explicit.


Question 5: A

Explanation: The orchestrator maintains global coordination, state, and goal tracking. Its failure can strand or misrepresent work across the entire operation, making checkpointing and recovery especially important.


Question 6: A

Explanation: Coverage validation checks that every expected unit of work has a result or an explicit failure state before synthesis. This directly reduces silent omissions.


Question 7: B

Explanation: Repeatable tests, edge cases, adversarial examples, and failure-category analysis expose behavior that a single successful demonstration cannot reveal.


Question 8: C

Explanation: Evaluation should use the least expensive reliable method first. Deterministic checks are preferred for deterministic behavior, model judges suit subjective behavior, and human review is reserved for high-risk or novel cases.


Question 9: A

Explanation: Operational evidence becomes valuable only when it drives changes to prompts, routing, controls, or processes. A closed feedback process connects incidents and telemetry to system improvement.


Question 10: B

Explanation: A strong handoff record preserves why the system was designed that way, which failure modes the choices address, what assumptions apply, and when future maintainers should reconsider the decisions.
