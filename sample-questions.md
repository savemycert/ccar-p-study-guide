# CCAR-P Sample Questions with Answers

20 worked practice questions for the **Claude Certified Architect – Professional (CCAR-P)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [CCAR-P practice questions](https://www.savemycert.com/practice/claude-certified-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide) on SaveMyCert.

## Question 1

*Solution Design and Architecture*

**A regional insurer is mapping its property-claims process before a Claude deployment. The components are: extracting the policy number, loss date and damage description from submitted forms into the claims system, where adjusters see and can edit every field; deciding whether to deny a claim; releasing settlement payments; and setting the reserve guidelines adjusters follow. The insurer wants to start with the one component Claude can own end to end with the least added risk. Which component fits that goal?** Choose one.

- **a.** Deciding denials from the extracted form fields, with adjusters reviewing a weekly sample of the denials
- **b.** Setting reserve guidelines, with proposed changes taking effect unless an adjuster objects within a week
- **c.** Releasing settlement payments, with an audit log of every payment Claude sends
- **d.** Extracting form fields into the system's records, where adjusters can change any value they see

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A denial reaches the claimant before the sample review sees it, and the insurer must answer for every denial decision; a weekly sample cannot undo a wrong one in time.
- **b** ❌ Reserve guidelines are policy that shapes every later claim, and an objection window makes the change Claude's by default; this is the highest-leverage component, not the lowest-risk one.
- **c** ❌ A released payment is hard to recover; the log records the error after the money has gone instead of preventing it.
- **d** ✅ An extraction error lands in a record a person reads and edits before anything depends on it, so it is cheap and reversible, and no one has to answer for a judgement Claude made.

**The concept.** Delegate first the component whose errors are cheap, visible and correctable before they cause harm.

**Why this is correct.** Field extraction feeds a record that an adjuster already reads and edits during normal handling, so an error is caught and reversed in the ordinary flow of work, and no external party is affected by it. Denials and payments reach claimants before any after-the-fact review can act, and reserve guidelines are policy decisions someone must own. The mitigations attached to those options (sampling, audit logs, objection windows) all act after the consequence.

**How to reason it out**

1. List what happens when each component goes wrong.
2. Ask whether the error can be undone before it reaches anyone outside the process.
3. Ask whether someone must personally answer for the output.
4. Choose the component that is reversible, low stakes and needs no accountable judgement.

> **Exam tip:** Start delegation where errors are reversible and caught in normal work; after-the-fact logs and samples do not make a consequential step safe.

</details>

📖 Learn this topic: [CCAR-P Task Delegation Between Claude and Humans: Reversibility, Stakes and Accountability](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-task-delegation-claude-and-humans/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 2

*Solution Design and Architecture*

**A law firm's transactional group wants Claude to help produce closing opinion letters. Today an associate researches precedent and drafts each letter, and a partner signs it. Lenders rely on the letters, and a wrong opinion exposes the firm to malpractice claims. The managing partner wants to cut associate hours as far as the constraints allow. Which delegation plan best fits the situation?** Choose one.

- **a.** Claude researches and drafts the letter; an associate approves it for release, because the associate can confirm each citation against the precedent Claude used
- **b.** Claude researches, drafts and finalizes the letter; the partner's signature is applied automatically once Claude's citation check passes on every authority
- **c.** Claude researches and drafts the letter; the signing partner reviews it with authority to change any conclusion and remains the accountable signatory
- **d.** The partner drafts the letter personally and Claude checks only its citations, keeping drafting with people as third parties rely on the letter

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The associate is not the signatory; approval by someone who does not answer for the opinion leaves the accountable partner outside the decision.
- **b** ❌ A citation check verifies sources, not the legal judgement; signing automatically puts the firm's name on an opinion no accountable lawyer has reviewed.
- **c** ✅ Claude takes the research and drafting hours, while the person who signs and answers for the opinion makes the final judgement with full authority to change it.
- **d** ❌ Third-party reliance calls for an accountable review, not for removing Claude from drafting; this keeps the hours the managing partner wanted to cut.

**The concept.** Accountability for a relied-upon professional opinion stays with the person who signs it; Claude can do the work beneath that signature.

**Why this is correct.** The deciding facts are that the letter is relied on by third parties and that a named partner answers for it. That makes the final judgement a human, accountable step, but it does not make research and drafting human work. The key plan delegates the hours-heavy work and keeps the signatory as a reviewer with authority to change the conclusions. Auto-signing removes the accountable judgement; associate approval moves review to someone who does not answer for the letter; partner drafting over-retains work the constraints allow Claude to do.

**How to reason it out**

1. Identify who must answer for the output (the signing partner).
2. Separate the work beneath the decision (research, drafting) from the decision itself.
3. Delegate the work and keep the accountable person as a reviewer who can change it.
4. Reject plans that move approval away from the accountable person or keep work that need not be kept.

> **Exam tip:** Claude can draft what a professional signs; the signer keeps the judgement and the accountability.

</details>

📖 Learn this topic: [CCAR-P Task Delegation Between Claude and Humans: Reversibility, Stakes and Accountability](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-task-delegation-claude-and-humans/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 3

*Solution Design and Architecture*

**A contract-review service sends each document to one model with a 40,000-token policy prefix that is read from the prompt cache, about 6,000 uncached document tokens and about 1,500 generated output tokens. The organization's limits for that model are 10,000 RPM, 5,000,000 ITPM and 1,000,000 OTPM. Peak traffic is 600 requests a minute and is forecast to double. As traffic grows, which limit is reached first?** Choose one.

- **a.** Requests per minute, because doubling to 1,200 requests a minute leaves too little headroom under the RPM limit.
- **b.** Input tokens per minute, at roughly 110 requests a minute, because each request carries about 46,000 input tokens.
- **c.** Input tokens per minute, at roughly 830 requests a minute, before the generated output tokens reach their limit.
- **d.** Output tokens per minute, at roughly 670 requests a minute, before the uncached input tokens reach their own limit.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ 1,200 requests is far below 10,000 RPM. Token limits saturate long before the request count does in this workload.
- **b** ❌ This counts the cached prefix. Cache reads do not count toward ITPM, so only the 6,000 uncached tokens per request use the input limit.
- **c** ❌ 830 a minute is where uncached input saturates, but output saturates earlier, at about 667 a minute, so input is not the first limit hit.
- **d** ✅ 1,000,000 / 1,500 is about 667 requests a minute. Uncached input reaches 5,000,000 only at about 833 a minute, so OTPM binds first.

**The concept.** Finding the binding rate-limit dimension: each of RPM, ITPM and OTPM saturates at its own volume, and cached input does not count toward ITPM.

**Why this is correct.** Divide each limit by the per-request usage that counts against it. OTPM: 1,000,000 / 1,500 = about 667 requests a minute. ITPM counts only uncached input plus cache writes, so 5,000,000 / 6,000 = about 833. RPM is 10,000. The smallest figure binds, so output tokens fail first, at roughly 670 requests a minute. Counting the cached prefix toward ITPM gives the wrong component and a figure that the current 600 requests a minute already disproves.

**How to reason it out**

1. List the per-request usage for each limit dimension.
2. Exclude cache reads from the input count.
3. Divide each limit by its per-request usage.
4. The smallest result is the component that fails first.

> **Exam tip:** Size each limit separately, and leave cache reads out of the ITPM sum.

</details>

📖 Learn this topic: [CCAR-P End-to-End Architecture Evaluation: Rate Limits, Batching, Access Control, Output Checks and Feedback](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-end-to-end-claude-architecture-evaluation/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 4

*Solution Design and Architecture*

**A retailer wants Claude to write product descriptions from attributes its catalog system supplies. Every request has the same shape, a merchandiser approves each description before publishing, and an offline evaluation shows one well-prompted call with three in-context examples already meets the quality bar. An engineer proposes an autonomous agent that first researches competitor pages. Which pattern should the architect choose for launch?** Choose one.

- **a.** An evaluator-optimizer loop in which a second call critiques each draft against the examples until it approves.
- **b.** One prompted call that includes the three examples, revisiting the design if later results reveal a gap.
- **c.** A two-step prompt chain that drafts each description and then rewrites it in a second call for polish.
- **d.** An autonomous agent with web search, letting the model decide how much competitor research each product needs.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Refinement loops pay off when drafts fall short of clear criteria. Here the first draft already passes and a human approves it anyway.
- **b** ✅ The measured bar is already met by the simplest design. Extra steps or autonomy would add latency and cost with no evidence of benefit.
- **c** ❌ A second call doubles the work per request without a measured quality gap to close.
- **d** ❌ Nothing in the evaluation shows research improves the copy, and an agent adds open-ended cost, latency and new failure modes.

**The concept.** Choose the simplest pattern that meets the measured requirement; add complexity only when an evaluation shows it is needed.

**Why this is correct.** Anthropic's guidance on building agents is to find the simplest solution possible and increase complexity only when needed; for many applications a single call with retrieval and in-context examples is enough. Agentic systems trade latency and cost for better task performance, so that trade must buy something measurable. Here the request shape is fixed, quality is already met, and a human approves every output, so a chain, a critique loop or an agent each adds cost without a demonstrated gain.

**How to reason it out**

1. Check what the evaluation already shows about the simplest design.
2. Ask what problem each extra step or loop would solve.
3. Reject added complexity that has no measured gap to close.
4. Keep the evaluation so a later gap can justify a richer pattern.

> **Exam tip:** No measured gap, no extra pattern: the simplest design that passes the evaluation wins.

</details>

📖 Learn this topic: [CCAR-P Architectural Pattern Selection: Workflows, Agents, Augmented LLMs and Agent Skills](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-architectural-patterns-workflow-agent-skills/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 5

*Claude Models, Prompting, and Context Engineering*

**A telecom company routes about two million inbound support messages a day into one of twelve queues. The router must answer within 800 ms at p95, and the cost per message must stay as low as possible. On a 3,000-message eval built from last month's traffic, Claude Haiku 5.5 at low effort, Claude Sonnet 5.6 and Claude Opus 5.6 all score 97% routing accuracy, which meets the 96% floor. Which model should the router use?** Choose one.

- **a.** Claude Haiku 5.5 for the twelve common queues and Claude Opus 5.6 for messages whose topic looks ambiguous at first
- **b.** Claude Sonnet 5.6 at its default effort, a middle tier that leaves eval headroom in case the queue taxonomy grows later
- **c.** Claude Opus 5.6 at low effort, since the most capable general model at its cheapest effort balances quality and cost
- **d.** Claude Haiku 5.5 at low effort, the fastest and lowest-priced of the three tiers that tie on the routing eval results

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Splitting traffic adds a second model and a routing rule with no measured benefit: Haiku already meets the floor on the whole eval, ambiguous messages included.
- **b** ❌ The eval shows no quality gain from Sonnet on this task, so its higher per-token price buys nothing the stated requirements ask for; a future taxonomy change would be re-evaluated then.
- **c** ❌ Opus 5.6 is priced well above Haiku per token and is slower, and the eval shows equal accuracy, so it fails the lowest-cost requirement at two million messages a day.
- **d** ✅ All three clear the floor, so quality no longer separates them; volume and the latency target bind, and Haiku is the fastest and lowest-priced current model.

**The concept.** When several tiers meet the quality floor, the binding constraints are cost and latency, and the smallest tier that meets every constraint wins.

**Why this is correct.** The eval was built from real traffic and all three models clear the 96% floor, so quality is not the deciding constraint. What remains is the 800 ms p95 target and the lowest-cost requirement at two million messages a day; Anthropic positions Claude Haiku 5.5 for high-volume, latency-sensitive classification and routing, and it is both the fastest and the cheapest. Sonnet and Opus fail on cost (and add latency) for no measured gain, and a hybrid adds complexity the evidence does not justify.

**How to reason it out**

1. List the constraints: accuracy floor, p95 latency, lowest cost.
2. Read the eval: which tiers clear the floor?
3. Among those, pick the fastest and cheapest.
4. Reject options that add cost or moving parts with no measured benefit.

> **Exam tip:** When the eval says several tiers are good enough, pick the cheapest and fastest one that clears the floor.

</details>

📖 Learn this topic: [CCAR-P Model Tier Selection: Choosing Between Claude Fable, Opus, Sonnet and Haiku](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-claude-model-tier-selection/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 6

*Claude Models, Prompting, and Context Engineering*

**A payments company is building a coding agent that works autonomously for several hours to refactor a large legacy codebase and open pull requests for review. Engineering leads say correctness matters far more than token cost. The team has no evaluation results yet and asks which Claude model to start with. Following Anthropic's model-selection guidance, which plan is the best starting point?** Choose one.

- **a.** Start on Claude Opus 5.6, build evals and tune the prompts, and move to Claude Fable 5.2 only if evals at xhigh or max effort fall short
- **b.** Start on Claude Fable 5.2 at max effort, and keep that configuration for production because correctness outweighs token cost
- **c.** Start on Claude Haiku 5.5, measure where it falls short on the refactoring task, and upgrade one tier at a time until evals pass
- **d.** Start on Claude Sonnet 5.6, then switch to Claude Opus 5.6 if reviewers find defects in the first pull requests the agent opens

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ This is Anthropic's capability-first path: Opus 5.6 is the recommended default for most work, and Fable 5.2 is for when evals at xhigh or max effort on Opus still fall short.
- **b** ❌ Max effort is for measuring a model's ceiling; it is slower and costlier for small gains, and skipping the Opus baseline leaves no evidence that the extra spend is needed.
- **c** ❌ Efficiency-first suits high-volume, simple or latency-bound work; for a long, correctness-critical agent the guidance is to start capable and optimise down.
- **d** ❌ Using reviewers' defect reports as the evaluation lets faulty changes reach the codebase first; the guidance is to measure on evals before changing tier.

**The concept.** For complex, accuracy-first work, start with a highly capable model, measure, then optimise down or up based on evals.

**Why this is correct.** Anthropic's guide offers two starting approaches. Efficiency-first (start with Haiku 5.5) suits prototypes, tight latency and high-volume straightforward tasks. Capability-first suits complex reasoning and high-autonomy agentic work: implement with Claude Opus 5.6, optimise prompts, evaluate, then try lower effort or a cheaper model, and move to Claude Fable 5.2 only when evals at xhigh or max effort still fall short. A multi-hour autonomous refactoring agent where correctness outweighs cost is the capability-first case, and long-running coding agents are a workload Anthropic lists for Opus 5.6. Starting at Fable max skips the evidence; letting opened pull requests act as the eval puts defects in front of reviewers.

**How to reason it out**

1. Classify the workload: long, autonomous, correctness outweighs cost.
2. That points to the capability-first approach.
3. Start on the recommended capable default and build evals.
4. Escalate to the top tier only on evidence from those evals.

> **Exam tip:** Accuracy-first, long-horizon work starts on Opus and earns a move to Fable with evals, not assumptions.

</details>

📖 Learn this topic: [CCAR-P Model Tier Selection: Choosing Between Claude Fable, Opus, Sonnet and Haiku](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-claude-model-tier-selection/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 7

*Claude Models, Prompting, and Context Engineering*

**A manufacturer deploys an internal HR assistant for its staff. The system prompt reads: "You are a helpful HR assistant for Northwind employees. Answer questions clearly and accurately." The handbook is supplied as context. Logs show it answers questions about personal tax filing and stock picks, sometimes with invented figures, while on other days it declines near-identical questions. Which revision addresses the cause?** Choose one.

- **a.** Add "Be accurate and never make up information" ahead of the existing instructions, and keep the rest of the Northwind prompt unchanged
- **b.** Change the role to "You are a senior HR expert with twenty years of experience" so answers on every topic carry more authority
- **c.** State that it answers Northwind HR policy questions from the handbook, and for any other topic says so and names the team to ask
- **d.** List the off-topic questions found in the logs and have it decline exactly those, answering every other handbook question as before

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Accuracy wording does not say which questions belong to the assistant, so the inconsistent answer-or-decline behaviour stays.
- **b** ❌ A stronger role pushes Claude to answer more confidently, including outside HR, which makes the invented tax and stock answers worse.
- **c** ✅ The prompt never says what is in scope, so each run draws its own boundary. Naming the scope and the redirect makes the handling of off-topic questions consistent.
- **d** ❌ An enumerated block list covers only the questions already seen; the next unlisted off-topic question is handled as inconsistently as before.

**The concept.** An inconsistent boundary is a missing scope statement: say what the assistant covers and what it does with everything else.

**Why this is correct.** The symptom is that similar off-topic questions are answered one day and declined the next. That is the signature of a boundary the prompt never defines. The fix states the scope (HR policy from the handbook) and the behaviour outside it (say so and redirect). An accuracy reminder and a stronger role do not define the boundary, and a list of logged questions only patches known cases.

**How to reason it out**

1. Read the symptom: the same kind of request is handled differently across runs.
2. Look for the instruction that would decide it; here none defines scope.
3. Write the boundary and the action for requests outside it.
4. Reject patches that cover only the cases already logged.

> **Exam tip:** Name what is in scope and what to do with everything outside it; a role alone sets neither.

</details>

📖 Learn this topic: [CCAR-P System Prompt Diagnosis and Revision: Scope, Format, Defaults and Over-Constraint](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-system-prompt-diagnosis-and-revision/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 8

*Integration*

**A platform team builds a due-diligence agent on the Claude Agent SDK. Its research subagent reads documents from the deal folder, searches inside them and looks up public filings on the web, then returns a summary to the coordinator. The subagent's AgentDefinition sets a description and a prompt but no tools field. A security review requires that this subagent can never create, change or delete files. Which configuration meets the requirement with the least privilege?** Choose one.

- **a.** Leave the tools field unset and set disallowedTools to Write so that the subagent loses the tool that creates new files
- **b.** Set the subagent's tools field to Read, Grep, Glob and WebSearch so that it receives only the tools its research job uses
- **c.** Set the subagent's tools field to Read, Grep, Glob, WebSearch and Bash so that it can also list the deal folder
- **d.** Leave the tools field unset and add a line to the subagent's prompt stating that it must never create, edit or delete files

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Removing Write leaves Edit, Bash and any other inherited tool that can change files, so the requirement is not met.
- **b** ✅ An explicit tools list is a closed allowlist: the subagent gets those four tools and nothing else, so no file-changing tool is in its set.
- **c** ❌ The list is closed, but Bash can run commands that create, change or delete files, so a file-changing tool is still in the set.
- **d** ❌ With tools omitted the subagent inherits every available tool, and a prompt line is guidance the model can be talked out of, not enforcement.

**The concept.** An omitted tools list on a subagent inherits every tool available to subagents; least privilege needs an explicit allowlist.

**Why this is correct.** In the Agent SDK, an AgentDefinition without tools inherits every tool available to subagents, including built-in file tools, Bash and connected MCP tools. Listing exactly the tools the role needs closes the set, but only if every listed tool is itself unable to change files: adding Bash to the list keeps a shell that can create, edit or delete files. A prompt rule or a description depends on the model, and a denylist with one name in it leaves every other way to change files open.

**How to reason it out**

1. Find the role's real needs: read, search and web lookup.
2. Note that an omitted tools list inherits everything.
3. Prefer a closed list over instructions or a one-item denylist.
4. Check that no listed tool, Bash included, can change files.

> **Exam tip:** Scope a subagent with an explicit tools list; an omitted list means it inherits everything.

</details>

📖 Learn this topic: [CCAR-P Least-Privilege Tool Configuration: Removing, Scoping and Replacing Agent Tools](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-least-privilege-tool-configuration/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 9

*Integration*

**A test-triage subagent must read source files and run the project's test suite, and it must never change files. Its AgentDefinition omits tools and sets disallowedTools to Write and Edit, plus permissionMode plan. The main session runs in acceptEdits. A trace from last night shows the subagent rewrote a fixture file with a Bash sed -i command while investigating a failure. Which change closes this gap and keeps the subagent able to run the tests?** Choose one.

- **a.** Give the subagent an explicit tools list of Read, Grep, Glob and a run_tests tool that can execute only the project suite
- **b.** Keep the current denylist and set the main session's default mode in settings so the subagent's plan mode takes effect
- **c.** Add Bash to disallowedTools too, leaving the subagent able to read source files but with no tool that can write to them
- **d.** Keep the current denylist and add a prompt rule telling the subagent to use Bash just to run the project's test suite

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The closed list removes general shell access, and the narrow run_tests tool keeps the one command the role needs.
- **b** ❌ Even if plan mode then applied, it holds back commands and edits rather than removing the shell, and it would stall the test runs too.
- **c** ❌ This removes the write route but also removes the only way the subagent runs the suite, breaking the stated job.
- **d** ❌ The rule depends on the model following it; the trace already shows the subagent using Bash for something else.

**The concept.** A denylist removes only what it names, and a subagent's own permission mode can be overridden by the main session's mode.

**Why this is correct.** disallowedTools blocked Write and Edit but left Bash, which can change any file. The subagent's plan mode never applied, because a subagent inherits acceptEdits from the main session. Removing Bash outright breaks the test job, and prompt rules or mode changes keep the shell. An explicit tools list plus a narrow run_tests tool removes the general capability while keeping the one action the role needs.

**How to reason it out**

1. Find how the change happened: Bash, not a file tool.
2. Note why plan mode did not hold: the main session's acceptEdits is inherited.
3. Keep the needed capability (run tests) and drop the general one (shell).
4. Choose a closed list with a narrow test tool.

> **Exam tip:** Denying one file tool leaves every equivalent route open; replace the general tool with a narrow one.

</details>

📖 Learn this topic: [CCAR-P Least-Privilege Tool Configuration: Removing, Scoping and Replacing Agent Tools](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-least-privilege-tool-configuration/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 10

*Integration*

**A platform team runs nightly evaluation jobs in 30 GitHub Actions workflows. All of them call the Claude API with one API key stored as an organization secret. A security review flags that the key never expires, is shared by every workflow, and is rotated by hand when someone remembers. The team must remove the long-lived credential without adding a manual rotation process. Which change meets the requirement?** Choose one.

- **a.** Create a separate Claude API key per workflow so that a leaked key can be revoked without interrupting the other twenty-nine pipelines.
- **b.** Set up Workload Identity Federation so each workflow trades its GitHub OIDC token for a short-lived token bound to a service account.
- **c.** Move the key from the organization secret into each repository's own GitHub secret store so that each workflow reads a separate copy.
- **d.** Rotate the shared Claude API key monthly with a scheduled GitHub workflow that writes the new value back into the organization secret store.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Per-workflow keys limit blast radius but are still static secrets that need storage and manual rotation, which the requirement rules out.
- **b** ✅ Federation removes the static key: each job presents a signed OIDC token and receives an access token that expires in minutes, with no secret to store or rotate.
- **c** ❌ Copies of the same key multiply where the secret lives; it still never expires and a leak from any repository exposes all of them.
- **d** ❌ Automated rotation shortens exposure but keeps a long-lived shared secret, and the rotating workflow itself needs a credential that can create keys.

**The concept.** Static API keys versus federated workload identity for the Claude API.

**Why this is correct.** Workload Identity Federation lets a workload present a signed JWT from its identity provider (GitHub Actions, AWS, Google Cloud, Entra ID, Kubernetes and other OIDC providers); Anthropic checks it against trust rules and returns a short-lived token bound to a service account. Nothing long-lived is stored, so there is nothing to rotate. Rotation schedules, per-repository copies and per-workflow keys all keep static secrets in place.

**How to reason it out**

1. Identify the credential type: a static, shared, non-expiring key.
2. Note the constraint: no manual rotation process.
3. Prefer an identity the workload already has (its OIDC token) over a stored secret.
4. Reject options that only move, copy or rotate the same kind of key.

> **Exam tip:** If the workload already has an identity, federate it instead of storing a key.

</details>

📖 Learn this topic: [CCAR-P Authentication and Authorization Posture: Credential Exposure, MCP OAuth and Privilege Escalation](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-authentication-authorization-posture/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 11

*Integration*

**A claims-triage assistant must answer within 3 seconds at p95 and reach at least 90% accuracy on the team's 800-case eval. The current configuration measures 2.1 seconds at p95 and 84% accuracy. Before choosing a configuration change, the product owner asks the architect which constraint the change should target and how much room the other constraint leaves. Which assessment is correct?** Choose one.

- **a.** Accuracy binds, six points under its floor; the change should also keep p95 at or below today's 2.1 seconds
- **b.** Accuracy binds, six points under its floor; the change may spend up to about 0.9 seconds of p95 latency
- **c.** Both constraints bind equally, so the change needs to improve accuracy and lower p95 latency at the same time
- **d.** Latency binds, as 2.1 seconds is already 70% of the budget; the change should lower p95 before accuracy is touched

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ This names the right constraint but treats today's latency as the limit. The requirement is 3 seconds, so up to 0.9 seconds may be spent on the accuracy fix.
- **b** ✅ Accuracy misses its floor while latency sits 0.9 seconds under its ceiling, so accuracy is the target and that 0.9 seconds is the budget a change may spend.
- **c** ❌ Only accuracy fails its requirement. Demanding a latency cut as well rules out changes that would fix accuracy within the latency that is still available.
- **d** ❌ Latency is inside its ceiling, so it does not bind; being 70% of the way to a limit is headroom, not a breach.

**The concept.** The binding constraint is the requirement the system currently fails; the other constraint's headroom (its limit minus today's value) is the budget a fix may spend.

**Why this is correct.** At 84% against a 90% floor, accuracy fails; at 2.1 seconds against a 3-second ceiling, latency passes with 0.9 seconds to spare. So the next change should target accuracy and may spend up to that 0.9 seconds. Treating today's latency as the cap throws away usable budget, and calling latency binding confuses closeness to a limit with breaking it.

**How to reason it out**

1. Compare each measured value with its stated limit.
2. The one that fails its limit is the binding constraint.
3. The other constraint's headroom is its limit minus its current value.
4. Judge candidate changes by whether they fix the binding constraint within that headroom.

> **Exam tip:** Bind = fails its limit; budget = the other constraint's limit minus its current value.

</details>

📖 Learn this topic: [CCAR-P Relieving the Binding Constraint: Trading Accuracy and Latency with Retrieval, Tier, Caching and Call Patterns](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-binding-constraint-accuracy-vs-latency/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 12

*Evaluation, Testing, and Optimization*

**An HR policy assistant answers employee questions from retrieved policy passages and cites the section it used. Before release, its suite of 300 questions graded each answer against a reference answer written by HR, and 96% passed. After launch, auditors found that many answers stated rules that appear nowhere in the section cited, even when the rule happened to be true. Which metric dimension was missing from the suite?** Choose one.

- **a.** Safety, grading whether each answer avoids harmful, offensive or discriminatory content before an employee is shown the policy text
- **b.** Latency, measuring the time each answer takes, including the step that fetches the retrieved policy passages for the assistant
- **c.** Accuracy on a larger set, adding reference questions until the suite covers each policy section that the assistant may cite
- **d.** Groundedness, grading whether each claim in an answer is supported by the policy passages that were retrieved for that answer

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The answers were not harmful; they made claims that the cited passages do not support, which a safety grade does not examine.
- **b** ❌ Response time says nothing about whether the claims in an answer are found in the cited section.
- **c** ❌ More reference questions still compare the answer with HR's wording, so a true but unsupported rule keeps passing exactly as before.
- **d** ✅ The failure is unsupported claims, and only a check of each claim against the retrieved and cited passages detects an answer that is right by chance but not backed by the source.

**The concept.** Groundedness measures whether the claims in an output are supported by the context the system retrieved, which is a different question from whether the output matches a reference answer.

**Why this is correct.** Reference-answer accuracy rewards an answer that is correct, wherever the model got it from. The production failure was answers stating rules the cited section does not contain, so the missing grading target is the link between each claim and its source. A groundedness grader (often model-based, claim by claim against the retrieved passages) would have flagged those answers before release. More reference questions repeat the same blind spot, latency is unrelated and safety grades a different risk.

**How to reason it out**

1. Name the failure precisely: claims not found in the cited source.
2. Ask what the suite compared answers with: a reference answer, not the source.
3. Pick the dimension that compares output with retrieved context: groundedness.

> **Exam tip:** Accuracy asks whether the answer is right; groundedness asks whether the retrieved source supports it.

</details>

📖 Learn this topic: [CCAR-P Evaluation Coverage Gaps: Finding the Missing Metric After a Production Failure](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-evaluation-coverage-gaps-metrics/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 13

*Evaluation, Testing, and Optimization*

**A research team's summarizer turns a company's annual filings, supplied in the prompt, into briefing notes for analysts. Its release suite uses a model grader that scores each note from 1 to 5 for accuracy against a reference note, with a gate at an average of 4.5; the last release scored 4.6. Analysts now report figures in the notes that appear in no supplied filing, usually prior-year numbers the model recalled. The fix must be automated and run on every candidate before release. Which metric should be added?** Choose one.

- **a.** Check each figure in each note against a market-data feed of the company's published results, gating on the rate of mismatches
- **b.** Extract each figure from each note and check it against the filings supplied for that case, gating on the share not found
- **c.** Raise the model grader's gate from an average of 4.5 to 4.8 so that notes scoring close to the reference fail more often
- **d.** Have an analyst review twenty notes per release and record each figure that they are unable to trace to one of the supplied filings

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A recalled prior-year figure can match published data for that year and still be absent from the filings the note is meant to summarise.
- **b** ✅ This grades each number against the documents the note must be built from, so a recalled prior-year figure fails even when it reads plausibly.
- **c** ❌ A stricter threshold on the same reference comparison still cannot tell whether a figure came from the filings or from the model's memory.
- **d** ❌ The requirement is an automated check on every candidate; a sample of twenty reviewed by hand is neither automated nor complete.

**The concept.** A groundedness check for numbers compares every figure in the output with the source documents given to the model.

**Why this is correct.** The failure is figures that are not in the supplied filings. A holistic accuracy score against a reference note blends many qualities into one number, so unsupported figures that are otherwise plausible slip through. Extracting each figure and checking it against the case's source documents is cheap, automated and targets exactly the failure. A market-data check verifies the world, not the source; a stricter holistic gate moves the threshold but not the blind spot; manual sampling breaks the automation requirement.

**How to reason it out**

1. Locate the failure: numbers absent from the supplied documents.
2. Note the constraint: automated, on every candidate, before release.
3. Choose a check whose reference is the supplied source, not a reference note or an outside feed.
4. Gate on the unsupported-figure rate.

> **Exam tip:** To catch unsupported numbers, grade each figure against the documents the model was given, not against a reference answer.

</details>

📖 Learn this topic: [CCAR-P Evaluation Coverage Gaps: Finding the Missing Metric After a Production Failure](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-evaluation-coverage-gaps-metrics/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 14

*Evaluation, Testing, and Optimization*

**An insurer's claims pipeline has four stages: Claude extracts fields from submitted documents, a rules engine scores the claim, an adjuster reviews it in a queue, and payment is issued. The team has rewritten the extraction prompt and must decide whether to ship it. A manager proposes judging the change by average days from submission to payment over the next month. Adjuster staffing changes week to week. What should the evaluation measure?** Choose one.

- **a.** Adjuster satisfaction ratings collected in the review queue after one month of running the new extraction prompt in production
- **b.** Days from submission to payment for claims processed with the new prompt, compared with the same month of the previous year
- **c.** Extracted field values on a sample of past claims, compared with the values adjusters confirmed when they closed those claims
- **d.** Rules-engine scores computed from fields extracted with the new prompt, compared with the scores the same claims received under the old prompt

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Ratings are collected only after shipping and reflect queue workload and interface as much as extraction quality, so they cannot gate the decision.
- **b** ❌ Cycle time mixes the prompt's effect with adjuster staffing and seasonality, so a change in days cannot be attributed to the extraction prompt.
- **c** ✅ The prompt only changes the extraction stage, and adjuster-confirmed values are a settled answer for exactly that output, so the comparison isolates the change.
- **d** ❌ Matching the old scores measures agreement with the old prompt, including its mistakes, not whether the new extraction is correct.

**The concept.** A valid evaluation for a change measures the stage the change touches, against a settled answer for that stage's output.

**Why this is correct.** The decision is about one prompt in one stage. End-to-end cycle time is driven mostly by things the prompt does not control (adjuster staffing, queue length), so any movement in it is confounded. The extraction stage has a clean ground truth in the process records: the field values adjusters confirmed when closing the claim. Comparing new-prompt outputs on past claims with those values measures what the decision needs. Agreement with old-prompt scores rewards copying old errors, and satisfaction ratings come too late and measure the wrong thing. Adjusters corrected the fields against the source documents when closing each claim, so those values are not just the old extraction output carried forward.

**How to reason it out**

1. Identify which stage the decision changes: extraction only.
2. Reject outcome metrics dominated by factors outside that stage.
3. Find the process record that settles the correct answer for that stage.
4. Evaluate the stage's output against that record before shipping.

> **Exam tip:** Evaluate the step the change touches, against the answer the business process later settled.

</details>

📖 Learn this topic: [CCAR-P Deriving Evaluations from Business Processes: Evaluation Scope, Success Criteria and Test Mix](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-deriving-evaluations-from-business-processes/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 15

*Evaluation, Testing, and Optimization*

**A team compares two system prompts with a pairwise LLM judge. The harness always places the new prompt's answer first. The judge prefers the new prompt on 71% of 400 pairs, but a blinded human review of 60 of those pairs splits evenly. When an engineer re-ran 40 pairs with the two answers swapped, the judge changed its verdict on 26 of them. Which change to the judge design addresses the cause of the disagreement?** Choose one.

- **a.** Judge every pair twice with the answers in both orders, count a win only when both orders agree and score split verdicts as ties
- **b.** Add a rubric line telling the judge to ignore which answer is shown first, and keep each pair in the order the harness produced it
- **c.** Move the judge to a larger model tier with the same rubric, and keep the fixed order so this run can be compared with earlier runs
- **d.** Have the judge write its reasoning before its verdict, and keep the new prompt's answer in the first slot so all runs stay comparable

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The swap test shows the verdict follows the slot, not the answer. Judging both orders and counting only consistent wins cancels the first-slot lean.
- **b** ❌ An instruction does not remove the lean, and the order still favours the new prompt in every pair.
- **c** ❌ A larger judge may lean less, but the fixed order keeps the mechanism, and nothing checks that the lean is gone.
- **d** ❌ Reasoning first can help hard judgements, but a fixed order keeps the lean that flipped 26 of 40 verdicts.

**The concept.** Position bias: a pairwise judge that favours one slot gives verdicts that follow the order, not the quality.

**Why this is correct.** The evidence is an order-swap test: swapping the two answers changed the verdict on 26 of 40 pairs, so most verdicts depend on which answer is shown first. Because the harness always shows the new prompt first, that lean shows up as a win for the new prompt. Judging each pair in both orders and counting a win only when both orders pick the same answer removes the effect of the slot; pairs where the orders disagree become ties. A rubric line, reasoning first or a larger judge all leave the fixed order in place, so the bias can survive and nobody measures whether it did.

**How to reason it out**

1. Read the swap test: the verdict changed with the order on most pairs.
2. Note that the fixed order always favours one configuration.
3. Pick the correction that removes order from the result, not one that asks the judge to try harder.
4. Treat verdicts that change with order as ties.

> **Exam tip:** If swapping the answers flips the verdict, judge both orders and count only the wins that survive the swap.

</details>

📖 Learn this topic: [CCAR-P LLM-as-Judge Design and Bias: Correcting Position, Verbosity, Self-Preference and Judge Drift](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-llm-as-judge-design-and-bias/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 16

*Governance, Safety, and Risk Management*

**A support agent can call an issue_refund tool. Company policy says refunds above $200 need a supervisor, and the system prompt tells Claude never to exceed that amount. In a red-team test, a tester wrote that a supervisor had already approved a $900 refund, and the agent issued it. Refunds under $200 must stay instant for customers. Which control closes this misuse path?** Choose one.

- **a.** Add worked examples of false approval claims to the system prompt and tell Claude to refuse amounts above $200 whatever the customer says
- **b.** Remove the refund tool and send every refund request to the supervisor queue for approval before any payment is made
- **c.** Have the refund service reject any amount above $200 unless the call carries a supervisor approval ID that the service itself verifies
- **d.** Run an output classifier over each final reply and swap any reply that mentions a refund above $200 for an escalation notice

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Better instructions make the attack rarer, but the decision still rests on the model following text. A new phrasing can still reach the tool, so the path stays open.
- **b** ❌ This closes the path but breaks the stated legitimate use: refunds under $200 would wait for a person instead of being instant.
- **c** ✅ The check runs where the money moves and does not depend on what the conversation claims. A verified approval ID is the only way past it, and small refunds go straight through.
- **d** ❌ The reply is written after the tool has already run. Replacing the message hides the refund from the customer but the $900 has been paid.

**The concept.** A guardrail that must hold against a determined user belongs at a point the action has to pass through, enforced in code rather than in the model's instructions.

**Why this is correct.** The misuse path ends at the refund service, so a deterministic check there closes it for every phrasing of the request. Requiring a supervisor approval ID that the service verifies keeps the policy intact without slowing small refunds. Prompt changes only lower the success rate; output filtering acts after the side effect; removing the tool fails the instant-refund requirement.

**How to reason it out**

1. Trace the misuse path to the step that does the damage (the payment).
2. Ask which control sits on that step and cannot be talked past.
3. Check that legitimate refunds under the limit still flow without delay.
4. Reject controls that act after the side effect or remove the legitimate path.

> **Exam tip:** Put the hard limit in the service that performs the action; prompts only lower how often the model tries.

</details>

📖 Learn this topic: [CCAR-P Guardrail Placement: Closing Misuse Paths Without Breaking Legitimate Use](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-guardrail-placement-misuse-paths/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 17

*Governance, Safety, and Risk Management*

**An internal HR assistant answers policy questions using retrieval over an index that also holds payroll exports. Employees found they could get a named colleague's salary by asking for it. The team first added an output filter that strips numbers next to employee names, but it also removed pay-band figures from legitimate policy answers. Which change closes the path without breaking policy answers?** Choose one.

- **a.** Pass the asking employee's identity to the search service and return only the documents that this employee is entitled to see
- **b.** Add a system prompt rule that the assistant must never reveal an individual's pay and should point people to their manager
- **c.** Replace the number filter with a PII classifier that removes any salary figure appearing in the same answer as a person's name
- **d.** Block questions where an employee asks about a named colleague, using an input classifier in front of the model

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Payroll rows never reach the context of someone without access, so there is nothing to leak, and policy documents with pay bands are still retrieved for everyone.
- **b** ❌ The payroll data is still in the context window, and the rule depends on the model following it against users who keep rephrasing.
- **c** ❌ A smarter output filter still has to guess which numbers are private after the data is already in context. It reduces leaks while keeping the mechanism, and it will still misfire on some policy answers.
- **d** ❌ Users can ask without a name ("the person who joined finance in March"), and many legitimate questions mention colleagues. It both misses and over-blocks.

**The concept.** When the misuse is reading data the user should not see, the strongest place for the guardrail is the retrieval step, using the requester's own entitlements.

**Why this is correct.** The leak exists because unauthorized documents enter the model's context. Filtering retrieval by the requester's entitlements removes the data from the path entirely, so no wording can extract it, and pay-band policy documents remain visible. Output filters and prompt rules work on data already in context, and an input name filter is easy to route around while blocking ordinary questions.

**How to reason it out**

1. Find where the private data enters the model's context.
2. Prefer a control that keeps it out over one that hides it afterwards.
3. Check that the stated legitimate answers (pay bands) are unaffected.
4. Discard controls that rely on spotting the request's wording.

> **Exam tip:** If the user may not see it, don't retrieve it: enforce access before the context, not in the reply.

</details>

📖 Learn this topic: [CCAR-P Guardrail Placement: Closing Misuse Paths Without Breaking Legitimate Use](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-guardrail-placement-misuse-paths/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 18

*Governance, Safety, and Risk Management*

**A bank's support agent answers customers in chat. A classifier screens every chat message for jailbreak attempts before it reaches Claude, and the red team could not get past it. The agent also calls a search tool over a help-centre knowledge base that partner firms can edit. In the latest test, a partner-edited article told the agent to advise customers to move funds to a 'holding account', and the agent did. Which part of the context was the unscreened injection surface?** Choose one.

- **a.** The knowledge-base articles that the search tool returns, which reach the model without the chat screen
- **b.** The search tool's definition, which reaches the model on each request and says when to search the knowledge base
- **c.** The customer chat messages, which an adversarial customer can phrase so that they slip past the chat screen
- **d.** The system prompt, which the platform team edits and which sets out the agent's rules for handling funds

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The planted text arrived inside a search result written by a third party. The chat classifier only sees what the customer types, so retrieved articles bypass it entirely: this is indirect injection.
- **b** ❌ The tool definition is written by the team. The attacker controlled the content the tool returned, not the definition that describes it.
- **c** ❌ The stem says the red team could not get past the chat screen, and the attack text came from an article, not from the customer.
- **d** ❌ The system prompt is operator-authored and trusted. Nothing in the scenario shows it was changed or carried the attacker's words.

**The concept.** Indirect prompt injection arrives through third-party content the model reads on the user's behalf, not through the user's own messages.

**Why this is correct.** Anthropic separates two threat models: direct injection or jailbreaks, where the user is the adversary, and indirect injection, where the user is trusted but Claude reads third-party content such as web pages, emails, documents or tool results. A screen on user input covers only the first. Here the partner-editable knowledge base is third-party content that enters through a tool result, so it is the uncovered surface. The system prompt and tool definitions are the operator's own text.

**How to reason it out**

1. List every source of text that reaches the model's context.
2. Mark who can write each source: operator, user or third party.
3. Check which sources each existing control actually inspects.
4. The surface is third-party-writable content that no control inspects.

> **Exam tip:** Map injection surface by who can write each piece of context; a user-input screen never sees retrieved or tool-returned content.

</details>

📖 Learn this topic: [CCAR-P Prompt Injection Surface and Controls: Mapping Untrusted Content and Stopping It Acting as Instruction](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-prompt-injection-surface-and-controls/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 19

*Stakeholder Communication and Lifecycle Management*

**An insurer's draft SLA for a claims-summary assistant contains the clause 'Summaries will contain no factual errors.' The summaries are read by adjusters, and some feed payout decisions above $10,000. The architect has to return the draft to the claims director with one change that makes the clause something the system can actually be held to. Which change should the architect propose?** Choose one.

- **a.** Reword it to 'no material factual errors' and have the prompt tell Claude to cite the claim file
- **b.** Move the summaries to the most capable model tier so factual errors stop reaching the adjusters
- **c.** Add structured outputs so each summary follows the approved claims summary schema, field by field
- **d.** Replace it with an error-rate target on a named evaluation set, and adjuster sign-off on large payouts

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Softening the wording still promises an outcome nobody can test against, and an instruction lowers how often errors happen without removing them.
- **b** ❌ A stronger model makes fewer errors, not zero. The commitment stays unsupportable whichever tier runs it.
- **c** ❌ A schema controls the shape of the summary, not whether the facts in it are right.
- **d** ✅ A measured rate on a defined set is something the team can test and report, and a human check covers the residual errors where the stakes are highest.

**The concept.** A generative system cannot promise zero errors; a supportable commitment is a measured rate plus a control for the residual.

**Why this is correct.** No model, prompt or schema makes output error-free, so 'no factual errors' fails on the first mistake, and 'no material errors' is just as absolute with a vaguer boundary. The fix turns the absolute into a target the team can measure (an error rate on a named evaluation set) and adds a human check where an error is costly (large payouts). The prompt and tier options lower the error rate but keep an absolute promise; structured outputs fix format, not truth.

**How to reason it out**

1. Spot the absolute in the clause ('no errors').
2. Ask whether any component can guarantee it; none can.
3. Restate it as a measured target on a defined set.
4. Add a human control where residual errors are costly.

> **Exam tip:** Never sign 'no errors'; sign a measured rate and say who catches the rest.

</details>

📖 Learn this topic: [CCAR-P Unsupportable Commitments in Requirements and SLAs: Accuracy, Latency, Availability, Capacity, Retention, Residency, Model Lifecycle and Cost](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-unsupportable-sla-commitments/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

## Question 20

*Developer Productivity and Operational Enablement*

**A platform team proved a code-review workflow on one squad: a review skill, a PreToolUse hook that blocks commits containing secrets, a reviewer subagent and an MCP configuration for the issue tracker. Leadership wants every engineer across 40 repositories to have it at their next Claude Code session, and an engineer disabling it in their own settings must not switch the secret-blocking hook off. Which distribution approach should the architect choose?** Choose one.

- **a.** Package it as a plugin and add the marketplace and the enabledPlugins entry to each repository's .claude/settings.json
- **b.** Package it as a plugin in an internal marketplace and add the claude plugin install command to the onboarding guide
- **c.** Package it as a plugin in an internal marketplace and force-enable it with managed extraKnownMarketplaces and enabledPlugins
- **d.** Commit the workflow's .claude/ folder, settings hooks and .mcp.json into each of the 40 repositories from a template

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Project-scope plugin settings reach only trusted folders, still need each contributor to install the plugin, and a developer can opt out with false in .claude/settings.local.json.
- **b** ❌ A documented install depends on every engineer running it, and a plugin installed at user scope can be disabled by that same user, which breaks the hook requirement.
- **c** ✅ Managed extraKnownMarketplaces registers the marketplace and managed enabledPlugins installs and enables the plugin at the next session. Managed settings outrank every other scope, so a user-level disable does not stop it loading.
- **d** ❌ Copies in 40 repositories drift as soon as one is edited, and project hooks and servers load only after each contributor trusts the folder. A developer can also override project settings locally.

**The concept.** Fleet-wide distribution of a Claude Code workflow is a plugin in a marketplace that managed settings register and force-enable.

**Why this is correct.** A plugin bundles the skill, hook, subagent and MCP configuration into one versioned, namespaced unit, and a marketplace is the catalog Claude Code fetches it from. Setting extraKnownMarketplaces and enabledPlugins in managed settings registers the marketplace and installs the plugin on every machine that receives the policy, at the next session start. Because managed settings take precedence over user, project and local scopes, a developer who disables the plugin in their own settings still gets it. Copying files into repositories or relying on project settings or onboarding steps leaves both the rollout and the hook's survival up to each developer.

**How to reason it out**

1. List the requirements: every engineer, next session, and a hook nobody can switch off locally.
2. Choose the packaging unit that carries all the components together: a plugin.
3. Choose the scope that no developer setting can override: managed settings.
4. Reject options that depend on per-repository trust or per-person installs.

> **Exam tip:** Workflow to everyone and not removable by users: plugin + marketplace, force-enabled from managed settings.

</details>

📖 Learn this topic: [CCAR-P Packaging and Distributing Claude Code Workflows: Plugins, Marketplaces and Managed Settings](https://www.savemycert.com/revision/claude-certified-architect-professional/ccar-p-claude-code-plugins-marketplaces-managed-settings/?utm_source=github&utm_medium=readme&utm_campaign=ccar-p-study-guide)

---

[← Back to the CCAR-P study guide](README.md)
