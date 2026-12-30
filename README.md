# CCAR-P Study Guide: Claude Certified Architect – Professional

A free, open study guide for the **Claude Certified Architect – Professional (CCAR-P)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/claude-certified-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/claude-certified-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide) are a one-time paid upgrade.

## Contents

- [What is free and what is paid for CCAR-P](#what-is-free-and-what-is-paid-for-ccar-p)
- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Solution Design and Architecture](#domain-1-solution-design-and-architecture)
  - [Domain 2: Claude Models, Prompting, and Context Engineering](#domain-2-claude-models-prompting-and-context-engineering)
  - [Domain 3: Integration](#domain-3-integration)
  - [Domain 4: Evaluation, Testing, and Optimization](#domain-4-evaluation-testing-and-optimization)
  - [Domain 5: Governance, Safety, and Risk Management](#domain-5-governance-safety-and-risk-management)
  - [Domain 6: Stakeholder Communication and Lifecycle Management](#domain-6-stakeholder-communication-and-lifecycle-management)
  - [Domain 7: Developer Productivity and Operational Enablement](#domain-7-developer-productivity-and-operational-enablement)
- [How to study for CCAR-P](#how-to-study-for-ccar-p)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## What is free and what is paid for CCAR-P

- **In this repo:** 20 original [sample questions](sample-questions.md), with every option explained.
- **On SaveMyCert, no account:** [25 sample questions](https://www.savemycert.com/practice/claude-certified-architect-professional/sample-questions/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide) with every option explained, plus 2 more practice questions a day.
- **Free account:** every lesson, 5 practice questions a day and one 10-question timed mock.
- **Pro, $39 once:** unlimited practice and full-length mocks. You pay once for this exam. It is not a subscription.

These questions follow the CCAR-P [exam guide, version 1.1](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf), in effect since December 7, 2026. None are copied from the real exam.

## Exam at a glance

| | |
|---|---|
| Exam code | CCAR-P |
| Level | Professional |
| Questions | 70 (60 scored) |
| Time limit | 120 min |
| Passing score | 720/1000 |
| Format | Scenario-based multiple choice |
| Exam fee | $175 |
| Valid for | 12 months |

Exam details change. Always confirm them in the official [Claude Certified Architect – Professional (CCAR-P) exam guide, v1.1 (effective December 7, 2026)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf) from Anthropic.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Solution Design and Architecture](#domain-1-solution-design-and-architecture) | 18% | 6 |
| 2 | [Claude Models, Prompting, and Context Engineering](#domain-2-claude-models-prompting-and-context-engineering) | 13% | 6 |
| 3 | [Integration](#domain-3-integration) | 21% | 8 |
| 4 | [Evaluation, Testing, and Optimization](#domain-4-evaluation-testing-and-optimization) | 17% | 7 |
| 5 | [Governance, Safety, and Risk Management](#domain-5-governance-safety-and-risk-management) | 16% | 6 |
| 6 | [Stakeholder Communication and Lifecycle Management](#domain-6-stakeholder-communication-and-lifecycle-management) | 7% | 3 |
| 7 | [Developer Productivity and Operational Enablement](#domain-7-developer-productivity-and-operational-enablement) | 8% | 3 |

That is 7 domains and 39 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Solution Design and Architecture

**Weight: 18%.** Delegating work between Claude and people, evaluating end-to-end architectures and orchestrator/subagent decompositions, choosing workflow, agentic, augmented-LLM or Skills-based patterns, value-based decisions under cost and SLA ceilings, and choosing the deployment surface and agent runtime.

- [ ] **Task Delegation Between Claude and Humans**
  <br>Deciding which parts of a business process go to Claude, stay with people or are shared, judged by reversibility, stakes and accountability.
  - 📖 Lesson: [CCAR-P Task Delegation Between Claude and Humans: Reversibility, Stakes and Accountability](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-task-delegation-claude-and-humans/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Assign components, not processes: isolate the decision that must stay human and delegate the preparation that feeds it.
  - Must know: Reversibility decides what Claude can own end to end; logs, samples and objection windows act after the effect and do not make an irreversible step safe, so gate every irreversible step before it runs.
- [ ] **End-to-End Architecture Evaluation**
  <br>Checking a proposed input-to-feedback architecture against scalability, maintainability and access-control requirements, and finding the component that fails first under load or a trust condition.
  - 📖 Lesson: [CCAR-P End-to-End Architecture Evaluation: Rate Limits, Batching, Access Control, Output Checks and Feedback](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-end-to-end-claude-architecture-evaluation/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Divide each rate limit by the per-request usage that counts against it; the smallest result is the component that fails first.
  - Must know: Cache reads do not count toward ITPM, cache writes do, and a per-request value before the cache breakpoint turns every read into a write.
- [ ] **Architectural Pattern Selection**
  <br>Choosing a workflow, agentic, augmented-LLM or Skills-based pattern under reuse, governance and risk constraints, and justifying the delegation boundary it sets.
  - 📖 Lesson: [CCAR-P Architectural Pattern Selection: Workflows, Agents, Augmented LLMs and Agent Skills](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-architectural-patterns-workflow-agent-skills/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Start with the simplest pattern that meets the bar; add workflow or agent complexity only when an evaluation shows the gain is worth its latency and cost.
  - Must know: The augmented LLM (one call with retrieval and tools) fits when the model must choose its own lookups but one turn is enough.
- [ ] **Orchestrator and Subagent Decomposition**
  <br>Evaluating an orchestrator/subagent split against observability and error-recovery needs, and finding where task boundaries, control flow or result synthesis will break.
  - 📖 Lesson: [CCAR-P Orchestrator and Subagent Decomposition: Task Boundaries, Error Recovery, Observability and Synthesis](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-orchestrator-subagent-decomposition/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Split work across subagents only when subtasks are found at runtime, are independent and hold more than one context can carry; fixed steps belong in a code-defined workflow, and narrow or coupled work in one agent.
  - Must know: Each delegation needs an objective, a scope with exclusions on one partitioning dimension, an output format and source guidance; check coverage against the request before delegating and before shipping.
- [ ] **Value-Based Architectural Decisions**
  <br>Picking the option that maximises a measurable business outcome under a cost or SLA ceiling, weighing proposals against efficiency, transformation, productivity, cost and performance.
  - 📖 Lesson: [CCAR-P Value-Based Architectural Decisions: Value Pillars, Cost and SLA Ceilings, Error Cost and Trade-offs](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-value-based-architectural-decisions/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Value is judged against the pillar the sponsor names; efficiency, transformation and productivity are different goals.
  - Must know: Prove value with the outcome metric against a baseline, plus a guard metric; use a randomised holdout when other factors move the outcome.
- [ ] **Deployment Surface and Agent Runtime Selection**
  <br>Choosing the Anthropic API, Amazon Bedrock, Google Vertex AI or Microsoft Foundry and an agent runtime (Messages API loop, Agent SDK or Claude Code, Claude Managed Agents) under residency, compliance, model-availability and ownership constraints.
  - 📖 Lesson: [CCAR-P Deployment Surface and Agent Runtime Selection: Anthropic API, Bedrock, Vertex AI, Foundry and Managed Agents](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-deployment-surface-agent-runtime-selection/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Who operates inference decides the data processor: AWS on Bedrock and Google on Vertex AI, but Anthropic on Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed), even though those bill through the cloud.
  - Must know: The Anthropic API pins inference only to the US (inference_geo us, Claude 4.6 and later); workspace geo governs storage, not inference. EU or other regional residency needs Bedrock or Vertex AI routing.

### Domain 2: Claude Models, Prompting, and Context Engineering

**Weight: 13%.** Choosing the model tier, diagnosing and revising system prompts, matching prompting techniques to failure patterns, context composition and token economics, cache breakpoints and Skill-based packaging, and reasoning effort and context lifecycle for long-running agents.

- [ ] **Model Tier Selection**
  <br>Choosing the Claude model tier that meets every binding latency, cost and quality constraint for a workload, and saying why each alternative fails.
  - 📖 Lesson: [CCAR-P Model Tier Selection: Choosing Between Claude Fable, Opus, Sonnet and Haiku](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-claude-model-tier-selection/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Tier selection is a filter: a configuration (model plus effort) that misses any binding constraint is out; pick the cheapest survivor.
  - Must know: Most workloads start on Opus 5.6; start on Haiku 5.5 for prototypes, tight latency and high-volume simple tasks, and move to Fable 5.2 only when Opus at xhigh or max falls short.
- [ ] **System Prompt Diagnosis and Revision**
  <br>Finding the underspecification in a system prompt that causes poor or inconsistent output, and revising it without over-constraining legitimate variation.
  - 📖 Lesson: [CCAR-P System Prompt Diagnosis and Revision: Scope, Format, Defaults and Over-Constraint](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-system-prompt-diagnosis-and-revision/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Inconsistent output means underspecified: something the prompt leaves open. The same wrong output on every run means a capability or reasoning gap a prompt edit will not fix.
  - Must know: A role says who Claude is, not what it covers; state the scope, what is out of it and where out-of-scope requests go.
- [ ] **Prompting Technique Selection**
  <br>Applying zero-shot, few-shot, prompted reasoning or native thinking, or structured output to fix an observed failure pattern without wasting tokens.
  - 📖 Lesson: [CCAR-P Prompting Technique Selection: Zero-Shot, Few-Shot, Native Thinking and Structured Outputs](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-prompting-technique-selection/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Start zero-shot with clear definitions, measure on a labelled eval, and add a technique only for a failure it addresses; repeat this when moving to a new model.
  - Must know: Few-shot examples fix conventions that are hard to describe; a rule that is easy to state should be stated first.
- [ ] **Context Composition and Token Economics**
  <br>Analysing what fills the context and how caching behaves against a token budget and call volume, to cut consumption without losing what the task needs.
  - 📖 Lesson: [CCAR-P Context Composition and Token Economics: Measuring, Caching and Trimming Claude's Context](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-context-composition-token-economics/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Measure before cutting: count the request with each component removed, using the production or target model ID on the token counting endpoint.
  - Must know: Token counts are pre-cache estimates of full input; Claude 4.7 and later models tokenize the same text into roughly 30% more tokens, so recount on the target model before a migration.
- [ ] **Cache Breakpoints and Reusable Packaging**
  <br>Placing cache breakpoints and packaging prompts as modules or Skills so stable content comes before dynamic content and reuse is maximised.
  - 📖 Lesson: [CCAR-P Cache Breakpoints and Reusable Packaging: Prompt Order, Breakpoint Placement and Skills](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-prompt-cache-breakpoints-skill-packaging/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: A cache hit needs a prefix identical up to the breakpoint, built in the order tools, system, messages; anything that varies must come after the cached content.
  - Must know: Order content from most widely shared to least: every call, then one session or tenant, then one request, with a breakpoint at each boundary worth caching.
- [ ] **Reasoning Effort and Context Lifecycle**
  <br>Setting reasoning effort and choosing context editing, the memory tool or compaction so a long-running agent keeps performing within latency and accuracy targets.
  - 📖 Lesson: [CCAR-P Reasoning Effort and Context Lifecycle: Effort, Task Budgets, Context Editing, Compaction and Memory](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-reasoning-effort-context-lifecycle/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Effort shapes every output token (text, tool calls and thinking); allocate it per step from an eval sweep and pick the cheapest level that meets every target.
  - Must know: Opus 5.6, Opus 5.5, Sonnet 5.6 and Haiku 5.5 default to medium; Opus 5 and other models default to high. Set effort explicitly and re-sweep after any model change, because levels are calibrated per model.

### Domain 3: Integration

**Weight: 21%.** Least-privilege tool configuration, authentication and authorization posture, relieving the binding accuracy or latency constraint, instrumentation gaps, retrieval architecture, choosing MCP, API/CLI or agent-to-agent connections, progressive discovery versus monolithic context, and production reliability controls.

- [ ] **Least-Privilege Tool Configuration**
  <br>Reviewing an agent's or subagent's tools against least privilege and minimal footprint, and deciding which to remove, scope down or replace with a context-efficient access pattern.
  - 📖 Lesson: [CCAR-P Least-Privilege Tool Configuration: Removing, Scoping and Replacing Agent Tools](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-least-privilege-tool-configuration/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Every tool must map to a step of the role's task; a tool the traces and the task never need should be removed, not gated, deferred or moved to a delegate.
  - Must know: An omitted tools list inherits everything, including tools added later; only an explicit allowlist meets a requirement about tools that do not exist yet.
- [ ] **Authentication and Authorization Posture**
  <br>Finding credential exposure and privilege-escalation risks in an integration design, and specifying the mitigation for each.
  - 📖 Lesson: [CCAR-P Authentication and Authorization Posture: Credential Exposure, MCP OAuth and Privilege Escalation](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-authentication-authorization-posture/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: If a workload already has an identity, federate it (Workload Identity Federation, IAM roles, GKE Workload Identity, managed identity) instead of storing a key, and give that identity only the role it needs.
  - Must know: If the agent can read a secret, assume an injected instruction can send it out: inject credentials at a proxy or vault placeholder outside the boundary, and scope the credential too.
- [ ] **Relieving the Binding Performance Constraint**
  <br>Choosing the change (retrieval depth, model tier, caching, call pattern) that relieves the binding accuracy or latency constraint at least cost to the other.
  - 📖 Lesson: [CCAR-P Relieving the Binding Constraint: Trading Accuracy and Latency with Retrieval, Tier, Caching and Call Patterns](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-binding-constraint-accuracy-vs-latency/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: The binding constraint is the one that fails today; the other constraint's distance from its own limit, not its current reading, is the budget a fix may spend
  - Must know: A percentile target is set by the slowest requests: trace what the tail shares instead of tuning the average
- [ ] **Instrumentation and Monitoring Gaps**
  <br>Finding the instrumentation gap that let a failure go unnoticed in a scaled agentic system, and choosing the monitoring that would have caught it.
  - 📖 Lesson: [CCAR-P Instrumentation and Monitoring Gaps: Finding Why a Failure Went Unnoticed in a Scaled Agentic System](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-instrumentation-monitoring-gaps/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Start from where the failure lived, then pick the signal at that layer that would have moved when it began, and check it against the stated detection window, privacy rule and noise rule.
  - Must know: Refusals, truncation and schema failures return HTTP 200: record every stop reason per route, treat model_context_window_exceeded as truncation, and never let a default branch call unknown values complete.
- [ ] **Retrieval Architecture Selection**
  <br>Choosing a pre-built RAG pipeline, agentic search with tools or full-corpus context by corpus, query pattern, latency and cost, and configuring contextual retrieval and fallbacks when indexing.
  - 📖 Lesson: [CCAR-P Retrieval Architecture Selection: Pre-built RAG, Agentic Search, Full-Corpus Context and Contextual Retrieval](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-retrieval-architecture-rag-agentic-search/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Small, stable, repeatedly queried corpus with cross-document questions: send it whole as a cached prefix instead of building RAG
  - Must know: Fitting in the window is not enough: volatile data, per-user rights or high volume (cached reads billed on every call) rule out full-corpus context; cache what is stable and look up what changes
- [ ] **Connection Mechanism Selection**
  <br>Weighing MCP, a direct API or CLI and agent-to-agent handoff against latency, security and statefulness constraints, and choosing the one they favour.
  - 📖 Lesson: [CCAR-P Connection Mechanism Selection: MCP vs Direct API or CLI vs Agent-to-Agent Handoff](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-mcp-vs-api-cli-vs-agent-handoff/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Use tools for well-defined operations with structured inputs and outputs; hand off to an agent only when the counterpart plans, may ask for input and keeps its internals private
  - Must know: A step that must always run with inputs the app already holds belongs in application code or inside the action's handler, never behind a tool the model may skip
- [ ] **Progressive Discovery vs. Monolithic Context Loading**
  <br>Deciding between progressive discovery and loading everything up front from the task's context demands and latency tolerance.
  - 📖 Lesson: [CCAR-P Progressive Discovery vs. Monolithic Context Loading: Tool Search, Skills and Just-in-Time Context](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-progressive-discovery-vs-upfront-context/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Choose the strategy whose costs fit the workload: context and tokens, latency from extra discovery steps, and accuracy from context rot and crowded tool selection
  - Must know: Fewer than 10 tools, used on nearly every request, under a tight latency target: load them up front and cache the tools prefix; deferral only adds a search
- [ ] **Production Reliability Controls**
  <br>Reading error traces or throughput data and specifying rate-limit handling, retry and backoff, idempotency for side-effecting tools or fallback routing without creating duplicate effects.
  - 📖 Lesson: [CCAR-P Production Reliability Controls: Retries, Backoff, Idempotency and Fallback Routing for Claude Integrations](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-production-reliability-retries-idempotency/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Find the layer that repeated the call before choosing a fix: a new tool_use id after an is_error result means the model retried, so the guard belongs in the tool.
  - Must know: Retry 429, 500, 504, 529, timeouts and connection errors; fail fast on 400, 401 and similar; follow x-should-retry when a response carries it, and cap retries after a 429.

### Domain 4: Evaluation, Testing, and Optimization

**Weight: 17%.** Finding evaluation coverage gaps, deriving evaluations from business processes, LLM-as-judge design and bias, experimental design for comparing configurations, root-cause isolation from logs and traces, cost and latency optimization, and model version migration.

- [ ] **Evaluation Coverage Gaps**
  <br>Working out which metric or grading target an evaluation suite lacked when a failure reached production, and the metric that would have caught it before release.
  - 📖 Lesson: [CCAR-P Evaluation Coverage Gaps: Finding the Missing Metric After a Production Failure](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-evaluation-coverage-gaps-metrics/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Every coverage gap is a missing dimension, a wrong grading target or an unrepresentative case set; scaling the existing metric fixes none of them.
  - Must know: Accuracy asks whether an answer is right; groundedness asks whether the supplied or retrieved source supports it, and citation support checks each cited source.
- [ ] **Deriving Evaluations from Business Processes**
  <br>Choosing the part of a business process that makes a valid evaluation for a decision (model change, prompt change, release gate), deriving its success criterion and test mix.
  - 📖 Lesson: [CCAR-P Deriving Evaluations from Business Processes: Evaluation Scope, Success Criteria and Test Mix](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-deriving-evaluations-from-business-processes/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Evaluate the step a decision changes, against the answer the business process later settled; end-to-end outcomes are confounded by every other stage.
  - Must know: A prompt change scopes to its step and output contract, a model change to every step the model serves, and a release gate to end-to-end replay of representative traffic.
- [ ] **LLM-as-Judge Design and Bias**
  <br>Correcting an LLM-as-judge or rubric evaluation that disagrees with human review by addressing position, verbosity, self-preference bias or judge drift.
  - 📖 Lesson: [CCAR-P LLM-as-Judge Design and Bias: Correcting Position, Verbosity, Self-Preference and Judge Drift](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-llm-as-judge-design-and-bias/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Calibrate a judge against independent human labels: report per-class agreement and a chance-corrected statistic, and measure reviewer-to-reviewer agreement as the ceiling.
  - Must know: Diagnose before correcting: each fact (order swap, length match, judge's model, anchor-set history) rules a bias in or out, and the fix must target the bias left standing.
- [ ] **Experimental Design for Configuration Comparison**
  <br>Designing a comparison of two prompt or model configurations within a sample and cost budget, including the trials per case needed to separate the effect from run-to-run variance.
  - 📖 Lesson: [CCAR-P Experimental Design: Comparing Prompt and Model Configurations with Trials, Paired Cases and Confidence Intervals](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-experimental-design-prompt-model-comparison/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: If an unchanged rerun moves the score as much as the gap you are judging, the gap is uninterpretable until both arms get more trials or more cases.
  - Must know: Score repeated trials by each case's share of passes, keeping every case and every planned trial in the analysis.
- [ ] **Root-Cause Isolation from Logs and Traces**
  <br>Isolating whether a failure comes from the prompt, retrieval, hallucination, a tool or subagent error or a model mismatch, and specifying the fix.
  - 📖 Lesson: [CCAR-P Root-Cause Isolation: Diagnosing Prompt, Retrieval, Hallucination, Tool, Subagent and Model Failures from Logs and Traces](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-root-cause-analysis-logs-traces/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Read the trace before choosing a fix: the five categories leave different evidence, and 'bigger model' or 'one more prompt line' without evidence is the usual wrong answer.
  - Must know: The root cause is the first step whose output departs from the truth; later steps are often faithfully processing a bad input.
- [ ] **Cost and Latency Optimization**
  <br>Reading cost and latency telemetry, including cache hit rates, to find where spend or delay concentrates and fix it without breaking the quality floor.
  - 📖 Lesson: [CCAR-P Cost and Latency Optimization: Reading Cost Telemetry, Cache Hit Rates and Latency Traces Without Breaking the Quality Floor](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-cost-latency-optimization-telemetry/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Rank spend by cost, not tokens: cache reads can be most of the tokens and a tenth of the bill, while output at a few percent of tokens is most of it.
  - Must know: A mean far above the median means a small slice carries the spend; fix that slice and test it against its own floor.
- [ ] **Model Version Migration**
  <br>Judging migration readiness from a deprecation timeline and regression results, and choosing to pin, re-tune prompts, re-baseline evaluations or defer.
  - 📖 Lesson: [CCAR-P Model Version Migration: Deprecation Timelines, Regression Results and When to Pin, Re-tune, Re-baseline or Defer](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-claude-model-version-migration/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Legacy means no more updates and no date yet — start testing; Deprecated means a replacement and a retirement date — finish before it; Retired requests fail with a 404 not_found_error.
  - Must know: The binding date is the surface operator's: Anthropic's dates cover the Claude API, Claude Platform on AWS, Anthropic-managed Google Cloud and Microsoft Foundry; Amazon Bedrock and Google-managed Claude set their own.

### Domain 5: Governance, Safety, and Risk Management

**Weight: 16%.** Guardrail placement, prompt injection surface and controls, risk assessment and ranking, human-in-the-loop checkpoints, architectural controls for compliance obligations, and identifying and mitigating bias.

- [ ] **Guardrail Placement**
  <br>Placing the control that closes a described misuse path without degrading a stated legitimate use.
  - 📖 Lesson: [CCAR-P Guardrail Placement: Closing Misuse Paths Without Breaking Legitimate Use](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-guardrail-placement-misuse-paths/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Every guardrail item states a misuse path and a legitimate use; the right control closes the first without breaking the second.
  - Must know: Input checks judge what is asked, output checks what is produced, action checks what is done; match each failure to its layer.
- [ ] **Prompt Injection Surface and Controls**
  <br>Mapping where untrusted content (retrieved documents, tool results, MCP responses, third-party Skills) enters the context, and the controls that stop it acting as instruction.
  - 📖 Lesson: [CCAR-P Prompt Injection Surface and Controls: Mapping Untrusted Content and Stopping It Acting as Instruction](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-prompt-injection-surface-and-controls/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Map injection surface by who can write each channel; a screen on chat input never sees retrieved documents, tool results, MCP definitions or Skills.
  - Must know: Trusted users do not make untrusted content safe: indirect injection comes from whoever wrote what the model reads.
- [ ] **Risk Assessment and Ranking**
  <br>Assessing a deployment for attack surface, failure modes, token and quota exhaustion and supply-chain risk, and ranking them by exposure.
  - 📖 Lesson: [CCAR-P Risk Assessment and Ranking: Attack Surface, Failure Modes, Quota Exhaustion and Supply-Chain Risk in Claude Deployments](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-ai-deployment-risk-assessment/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Exposure = reach × impact: who can write the input that drives the path, and what the path can do. Untrusted documents give an internal agent outside reach.
  - Must know: Count only controls that hold if the model is fully manipulated — code checks, scoped credentials, hard limits, human approval before the action. Prompt rules and self-reported confidence do not count; logs and audits only detect.
- [ ] **Human-in-the-Loop Checkpoints**
  <br>Placing human approval where irreversible or high-stakes actions occur, with gates that pause execution without stalling acceptable-risk paths.
  - 📖 Lesson: [CCAR-P Human-in-the-Loop Checkpoints: Placing Approval Gates on Irreversible Actions Without Stalling Safe Work](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-human-in-the-loop-checkpoints/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Reversibility and stakes decide gate placement: gate the commit that cannot be undone, not the start of the workflow or every step.
  - Must know: Pre-execution approval prevents; logs, batches and morning reviews only detect, so they suit actions a reviewer can reverse.
- [ ] **Architectural Controls for Compliance Obligations**
  <br>Choosing the controls (residency and deployment surface, retention and zero data retention, PII redaction, audit logging, tenant isolation) that evidence a compliance obligation.
  - 📖 Lesson: [CCAR-P Compliance Controls: Data Residency, Zero Data Retention, PII Redaction, Audit Logging and Tenant Isolation for Claude](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-ai-compliance-controls-data-residency/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: A control evidences an obligation only on the same dimension: zero data retention is not residency, workspace geo is not retention, and a vendor copy is not your audit trail.
  - Must know: On the Anthropic API, inference_geo (us or global, Claude 4.6+ only) decides where the model runs; workspace geo, fixed at creation, decides storage at rest and endpoint processing.
- [ ] **Bias Source Identification and Mitigation**
  <br>Judging the evidence when results differ across groups, and matching the mitigation to the source: data, prompt framing or evaluation design.
  - 📖 Lesson: [CCAR-P Bias Source Identification and Mitigation: Judging Disparity Evidence and Fixing Data, Prompt-Framing and Evaluation Bias in Claude Systems](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-bias-source-identification-mitigation/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: A raw outcome gap mixes treatment with case mix. Compare groups within strata of the documented criteria; only the residual gap is evidence that needs a source.
  - Must know: If within-stratum rates match and swaps show no effect, the model applies the policy evenly; whether a criterion with disparate impact is justified is a policy owner's decision.

### Domain 6: Stakeholder Communication and Lifecycle Management

**Weight: 7%.** Spotting commitments in requirements or SLAs that the architecture cannot meet, revising architecture decision records, and making operational handoff packages complete.

- [ ] **Unsupportable Commitments in Requirements and SLAs**
  <br>Spotting a commitment in discovery notes or a draft SLA the architecture cannot meet, and the clarification or design change that resolves it.
  - 📖 Lesson: [CCAR-P Unsupportable Commitments in Requirements and SLAs: Accuracy, Latency, Availability, Capacity, Retention, Residency, Model Lifecycle and Cost](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-unsupportable-sla-commitments/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Every promise needs a component that guarantees it; flag the ones that rest on a best-effort tier, a typical run time or the model's own behaviour.
  - Must know: Fix a gap by clarifying the requirement or changing the design, while keeping the stakeholder's real need and every stated binding constraint.
- [ ] **Architecture Decision Records**
  <br>Revising a decision record that misses a stakeholder constraint so the trade-off and residual risk are explicit, without overstating certainty about model behaviour.
  - 📖 Lesson: [CCAR-P Architecture Decision Records: Stakeholder Constraints, Trade-offs, Residual Risk and Evidence-Bounded Claims](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-architecture-decision-records/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: A decision record is reviewable when each stakeholder can check its claims: constraints tested, trade-off stated, residual risk bounded and owned, revisit triggers named.
  - Must know: A constraint missing from the context means the decision was never tested against it. Add it with the result, including "partly met" and the open half.
- [ ] **Operational Handoff Completeness**
  <br>Finding the missing assumption, dependency or runbook element in a handoff package, and the documentation that closes the gap.
  - 📖 Lesson: [CCAR-P Operational Handoff Completeness: Assumptions, Dependencies and Runbooks for a Claude System](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-operational-handoff-runbooks/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Record the exact model ID, the retirement date from the schedule that governs the surface in use (Bedrock and Google-managed Vertex AI publish their own), and an evaluated migration runbook.
  - Must know: Credentials must belong to the receiving organization; rotate by creating, updating, rolling, confirming and only then revoking.

### Domain 7: Developer Productivity and Operational Enablement

**Weight: 8%.** Packaging and distributing Claude Code workflows across an organization, configuring the Agent SDK or Claude Code for team workflows, and keeping people accountable for AI-generated code.

- [ ] **Packaging and Distributing Claude Code Workflows**
  <br>Distributing a proven Claude Code workflow as a plugin (skills, hooks, subagents, commands, MCP configuration) through a marketplace and managed settings, and deciding what is enforced centrally.
  - 📖 Lesson: [CCAR-P Packaging and Distributing Claude Code Workflows: Plugins, Marketplaces and Managed Settings](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-claude-code-plugins-marketplaces-managed-settings/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Package once, distribute centrally: a plugin in a marketplace, registered with managed extraKnownMarketplaces and force-enabled by its full plugin@marketplace ID in managed enabledPlugins, reaches every machine and survives a developer disabling it.
  - Must know: Instructions go in skills, must-hold rules in hooks; a CLAUDE.md at the plugin root is not loaded, and plugin subagents ignore permissionMode, hooks, mcpServers and initialPrompt.
- [ ] **Agent SDK and Claude Code Configuration**
  <br>Configuring permission modes, hooks, subagent definitions and headless or CI operation in the Agent SDK or Claude Code to fit a team workflow and its guardrails.
  - 📖 Lesson: [CCAR-P Agent SDK and Claude Code Configuration: Permission Modes, Hooks, Subagents and Headless Runs](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-claude-code-agent-sdk-configuration/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Pick the permission mode for what must flow and what must wait: acceptEdits for edits without prompts, plan for one review before changes, dontAsk for unattended runs, bypassPermissions only in isolated environments.
  - Must know: Repository settings files cannot start a session in auto or bypassPermissions; an escalated mode comes from the command line or SDK options of whoever launches the run.
- [ ] **Accountability for AI-Generated Code**
  <br>Finding the review or accountability control that keeps people owning AI-generated code in a team adopting AI-assisted development.
  - 📖 Lesson: [CCAR-P Accountability for AI-Generated Code: Human Ownership, Review Controls and Claude Approvals](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-accountability-ai-generated-code/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
  - Must know: Whoever submits AI-generated code owns it as if they typed it, and the approver owns the review; the model and the tooling team never do.
  - Must know: Unattended agent work needs a named human sponsor from the owning team, recorded on the pull request.

## How to study for CCAR-P

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [CCAR-P revision notes](https://www.savemycert.com/revision/claude-certified-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide), free with an account.
2. **Practice straight after reading.** Answer [CCAR-P practice questions](https://www.savemycert.com/practice/claude-certified-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [CCAR-P mock exam](https://www.savemycert.com/mocks/claude-certified-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [CCAR-P cheat sheet](https://www.savemycert.com/cheat-sheet/claude-certified-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked CCAR-P questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Claude Certified Architect – Professional (CCAR-P) exam guide, v1.1 (effective December 7, 2026)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf): the official source (Anthropic)
- [CCAR-P certification overview](https://www.savemycert.com/certifications/claude-certified-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)
- [CCAR-P revision notes](https://www.savemycert.com/revision/claude-certified-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide): every lesson, free with an account
- [CCAR-P practice questions](https://www.savemycert.com/practice/claude-certified-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide): with an explanation on every option
- [CCAR-P mock exams](https://www.savemycert.com/mocks/claude-certified-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [CCAR-P cheat sheet](https://www.savemycert.com/cheat-sheet/claude-certified-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Anthropic. Claude Certified Architect – Professional and CCAR-P are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
