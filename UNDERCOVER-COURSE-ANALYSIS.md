# UnderCover course project: ideas for the shop assistant

**Analysis date:** 2026-12-03
**Purpose:** identify the course's reusable engineering practices and product patterns for the future FastAPI shop assistant. This is an analysis report only. The shop's AI work remains paused while the course is in progress.

## Executive summary

**The valuable thing in UnderCover is not one prompt or agent framework. It is the delivery method around the agent:** define a business task, compare a direct baseline with an agent, measure against reference answers, keep business rules in code, constrain tools through the application, pause for a human where consequences matter, and test recovery and security as part of the product.

That method maps well to the shop. The claims domain does not. The course agent can decide a claim and arrange a payout subject to a handler's sign-off. The shop assistant should not approve or issue refunds. It can explain, retrieve, draft and — after explicit customer confirmation — create a refund **request**. The store's existing refund saga and admin decision remain the authority.

The strongest ideas to carry forward are:

1. **Prove an agent is needed.** The course's Week 1 Day 2 lab compares a direct model call with a tool-using agent. Its guide says the agent was slower, cost more and did no better on a fixed task. This is a useful brake on "agent for everything".
2. **Measure on task cases before tuning.** Use synthetic shop cases with a known answer, expected tool calls, authorization expectations and expected escalation. Keep evaluation inputs separate from prompt development and agent context.
3. **Put rules and authority in code.** An LLM can interpret a request; the shop API enforces ownership, prices, stock, refund eligibility and final approval.
4. **Treat durability and idempotency as product requirements.** The course tests interruption, restart and duplicate actions. This maps directly to refund requests and approvals, but only if the shop's write APIs support safe retry.
5. **Treat customer content as untrusted input.** Reviews, refund reasons and product descriptions can contain prompt injection. Screening can help, but server authorization and narrow tools are the actual security boundary.

## What I inspected

I read the course's `AGENTS.md`, README, main-branch product documents, all `guides/for_agents` guides, all eight official product briefs, and the prose in the rest of `guides/`. I inventoried all 32 `week*.ipynb` notebooks. For the 14 AI/architecture-focused notebooks, I inspected markdown and statically indexed code imports, definitions and key framework calls; I did not review every code cell line by line. For the remaining notebooks, I inspected headings and guide summaries. I also inspected selected implementation and test files from the available `origin/week3day5-end` reference branch to check how the design appears in code. I reviewed the shop's `AI-SUPPORT-PLAN.md`, `COURSE-ALIGNMENT.md`, refund routes and schemas to find integration assumptions.

I did **not** read `.env` or other secret contents, open `data/evals/`, execute any course notebook, run the application, or modify the UnderCover repository. The UnderCover worktree already had a local modification to `setup/setup.ipynb`; I left it untouched. The repository has no `LICENSE` file on `main` or `week3day5-end`. I inventoried but did not review all 284 community-contribution files individually.

### Important snapshot distinction

The checked-out UnderCover `main` is at `93c0867` and is a hello-world skeleton. Its `docs/STATUS.md` says that it has a health endpoint, a first agent tool that checks the backend, a one-page dashboard and one E2E test. The complete course implementation is on the day-end branches; the latest available reference I inspected is `origin/week3day5-end` at `6d50052`.

Do not infer that a pattern described below is already present on the student's current `main`. The end branches are reference implementations that demonstrate the course's progression. Also, the `main` branch has no `docs/PLAN.md` yet; it is created as part of the pilot build.

## The course's progression

### Week 1 — from model calls to a harness

- **Day 2 compares a fixed call with an agent.** It starts with model calls that return structured claim decisions, then adds a tool-using agent. The business lesson is that an agent is not inherently better: try the simpler workflow first and compare accuracy, latency and cost on the actual task.
- **Day 3 uses a coding agent under a delivery process.** The student writes a phased plan with observable acceptance criteria, implements it, tests, reviews and commits. This is the agent development lifecycle for building software with an agent; it is separate from the product agent that will later handle claims.
- **Day 5 makes the harness explicit.** The course moves from prompt engineering to context and harness engineering: tools, context, workflow, state, subagents, permissions, observability and improvement. In the product, the claim agent gets an explicit goal and tools; fixed-order or safety-critical work lives in code.
- **Harness review is substantive.** The `HUMAN_REVIEW_HARNESS.md` reference documents a review that found overly prescriptive instructions and messy code even though the tests passed. A green check is necessary, not a substitute for review.

### Week 2 — evaluation, retrieval and controlled autonomy

- **Evals and observability:** score against handler references; separate decision correctness from payout accuracy; measure mistake cost, straight-through share, latency and model cost. Traces help explain individual runs. The guide cautions that small samples are noisy.
- **Agentic retrieval, MCP and memory:** retrieve relevant policy/context rather than paste whole documents into every prompt. The course distinguishes reference data, the system of record and the agent's memory. Its experiment checks retrieval quality rather than assuming that a vector store helps.
- **Durable state and human-in-the-loop:** a hand-written LangGraph graph saves checkpoints, pauses for a handler and resumes. The backend remains responsible for preventing duplicate payment. A checkpoint does not undo an external side effect.
- **Swarms:** a model-free dispatcher fans out independent claim work with a concurrency cap. The course presents parallelism as a measurable throughput option, not as the default agent architecture.
- **Self-improvement:** the improver can propose a bounded change, but a handler approves it; a held-out evaluation decides whether to keep it. The system keeps objectives, evaluation sets, spending limits and allowed models outside the improver's authority.

### Week 3 — security, context and deployment

- **Discovery and governance:** define a business baseline and success criteria, choose an autonomy level by action, consider privacy and ownership, and plan handover. This is FDE work, not prompt writing.
- **Prompt injection and API authority:** the course adds a check for instructions hidden in claim text, an API key for agent operations and a Gateway policy. The reference code still treats enforcement in the backend/Gateway as authoritative; model screening is not the security boundary.
- **Context layer and memory:** data governance owns source files with provenance; the context server exposes read-only lookups; the system of record remains behind the app API; personal memory is scoped by customer. The claim UI records which context files were used.
- **Runtime and Copilot:** deployment adds session and timeout behavior, durable work, sign-off/send-back and a handler-facing Copilot. The Copilot has its own identity and permissions. It confirms before payment, and code computes success-criteria figures.

## What the labs demonstrate in practice

I statically reviewed the markdown and source structure of the core AI/architecture notebooks. I did not execute
notebook cells, access `data/evals/`, or inspect saved cell outputs. The free notebooks are alternatives and cost
notes; they do not change the main learning sequence.

| Lab | Practical method shown | Transfer lesson for the shop |
|---|---|---|
| `week1day2.ipynb` | The same `ClaimDecision` schema is used first for direct model calls and then a tool-using agent; both are scored for decision + payout tolerance, cost and time. The agent adds `get_policy` and `record_decision` | Keep a non-agent baseline. A fixed workflow may be cheaper and just as accurate without an agent |
| `week1day5_lab1.ipynb`, `week1day5_lab2.ipynb` | Two harness experiments give a queue agent a temporary filesystem workspace, a task list and one subagent per claim; they use Claude Agent SDK and Deep Agents respectively | Compare a harness on a task, but treat the product brief as the production design. Do not copy the lab workspace or framework just because it is demonstrated |
| `week2day1.ipynb` | Langfuse datasets/experiments compare a baseline payout with a deterministic payout tool; item and run evaluators track decision accuracy, payout accuracy, kappa, error cost and model spend | Put money math in tested code; use traces to explain failures and evaluate business outcomes, not only prose quality |
| `week2day2.ipynb` | A Qdrant MCP server stores/searches reference facts; an agent with read-only search is compared with one without memory, including a `found_fact` score | Retrieval needs a target fact, source and an eval. MCP is an integration surface, not a requirement for every tool; keep reference knowledge apart from user memory |
| `week2day3.ipynb` | A hand-built graph uses `PostgresSaver`, `interrupt()` and `Command(resume=...)`; payment has an `ON CONFLICT DO NOTHING` guard | A checkpoint does not reverse a payment. Make side effects idempotent in the system of record, and test crash/restart paths |
| `week2day4.ipynb` | A dispatcher first fans out a one-second stand-in with `Send` and `max_concurrency`, then retries a simulated 429 before running model-backed workers and timing them | Orchestration can be deterministic. Add parallel workers only for measured throughput needs, with per-user and per-order isolation |
| `week2day5.ipynb` | Jev grades rationales against references; the improver sees evaluation mistakes but only held-out aggregate scores, proposes versions/recipes, waits for approval and runs repeated held-out checks under a budget | Self-improvement needs a frozen eval set, held-out data, noise/tolerance, budgets and human approval. The production branch adds durable state beyond the lab's in-memory checkpoint |
| `week3day2_lab1.ipynb`, `week3day2_lab2.ipynb` | A keyword injection check is tried first, then a structured model check and false-alarm scan; a separate API key and Gateway policy protect operations | Keyword filters are brittle and model checks can err. Backend authorization and the absence of dangerous tools must remain the real controls |
| `week3day3.ipynb` | Context data has ownership/provenance; the MCP server exposes read-only lookups; customer memory is separate | Separate current shop facts from policy context and personal memory. Keep memory tenant-scoped and out of eval runs unless explicitly tested |
| `week3day4_lab1.ipynb`, `week3day4_lab2.ipynb` | AgentCore Runtime sessions and deployment are tested, including long work and resume | Runtime/session behavior changes failure semantics; deployment is a later measured need, not a starting dependency |
| `week3day5_lab1.ipynb` | A handler-facing Copilot combines reads, actions, confirmation and durable conversation state | The interaction can be chat, inline workflow or background report; consequential actions still need confirmation and server checks |

### What the source cells add beyond the guides

Static inspection of the core lab cells makes several design choices concrete:

- **Week 1 Day 2:** `ClaimDecision` is a Pydantic structured-output schema. The direct path scores decision plus payout tolerance and records time/cost; the agent path adds a policy lookup tool and a decision-recording tool. In that lab the recorder is an in-memory dictionary, so it demonstrates the interaction contract, not production persistence or authorization.
- **Week 2 Day 1:** Langfuse's dataset items carry expected outputs. An item evaluator and a run evaluator calculate correctness, mistake cost, kappa and aggregate measures. The payout experiment changes one thing—the deterministic payout tool—so the result can be attributed more cleanly than a broad prompt rewrite.
- **Week 2 Day 2:** the lab first teaches a standalone memory assistant that writes and retrieves facts through Qdrant MCP, then gives a claim agent read-only retrieval and scores whether required facts were found. That lab memory experiment is not the final product memory design; the later product uses scoped customer memory and keeps evaluations independent of it.
- **Week 2 Day 3:** the lab moves from `create_agent` to a hand-written `StateGraph`, adds an `interrupt()` for handler approval and a Postgres checkpointer. Its payment insert uses `ON CONFLICT DO NOTHING` to show a repeated payment is harmless. The lab's `start_fresh` cleanup is notebook setup, not a production recovery policy.
- **Week 2 Day 4:** the dispatcher is first tested against a one-second stand-in at concurrency 1, 5 and 25; only then does it run model-backed claim agents with a retry policy. This is a useful prototype pattern: validate orchestration and speedup without model variance or spend first.
- **Week 2 Day 5:** the improver reads evaluation mistakes and weak explanations, proposes a configuration, and a human approves before evaluation. It evaluates a candidate once on development cases and twice on held-out cases, applies noise/tolerance and cost budgets, and may roll back. The notebook keeps state in process globals and an in-memory checkpointer; the product branch replaces those with durable backend records and Postgres state.
- **Week 3 Day 2:** the lab tests a phrase list, demonstrates a reworded injection that bypasses it, then tries a structured model screen and checks false alarms on ordinary claims. The separate key/Gateway policy lab shows why model screening cannot own authorization.

These examples support the report's main transfer: isolate one hypothesis per experiment, preserve a baseline, measure correctness and cost, and move invariants into typed tools and backend code. They also show that a lab prototype often omits production persistence and security by design; check the product brief and final build before treating notebook code as the implementation pattern.

### Practical cautions visible in the labs

- **Small evaluation sets are noisy.** A single 25-case run cannot support a fine-grained model ranking. Repeated comparisons and held-out cases matter; do not tune on the final holdout.
- **Free-model routing is variable.** A rotating “free” model is useful for learning, but not a stable benchmark. The guide also warns that free endpoints may train on prompts; never send client data without provider and client approval.
- **Business logic belongs in code.** The payout lab's improvement is not a longer prompt; it is a deterministic tool. The same applies to shop totals, refund eligibility and stock.
- **Screening is not authorization.** The injection lab explores classifiers and false alarms; server-side ownership, role checks and an allow-listed tool set remain necessary if the classifier misses an attack.
- **Retries need side-effect boundaries.** The durable and runtime labs distinguish “request never reached the app” from “request may have started.” The shop's refund-request write needs idempotency/reconciliation before an agent can safely retry it.
- **Cloud labs have a lifecycle and cost.** Week 3 creates AWS resources and includes teardown. No resources should be created for the shop without an approved cost and teardown plan.

## The rest of `guides/`: the supporting FDE skill set

The guide notebooks are not all about agents. They add foundations that matter to an FDE because an AI project
still depends on APIs, debugging, project setup, collaboration and deployment. The most useful for a later shop
assistant are:

| Guide | What it teaches | Relevance to the shop / audit idea |
|---|---|---|
| `guides/12_starting_your_project.ipynb` | Start as a scientist: define success, inspect data, prototype competing approaches, then build. Treat architecture as a question to test, not the first deliverable | **Highest-value supporting guide.** For an opportunity audit, ask what evidence proves the workflow matters and how a pilot would be evaluated before designing an agent |
| `guides/07_vibe_coding_and_debugging.ipynb` | Small, independently testable changes; ask for simple alternatives and independent review | Matches the shop's small PBI and review discipline. Multiple-model opinions are input to a decision, not a correctness oracle |
| `guides/08_debugging.ipynb` | Reproduce an error in a short example, then simplify until the cause is visible | Directly useful for tool/API failures, stale tokens, retry behavior and idempotency bugs |
| `guides/09_ai_apis_and_ollama.ipynb` | An SDK is an HTTP client, not the model itself; OpenAI-compatible endpoints; cloud/local tradeoffs and usage cost | Helps separate model/provider from agent framework and the shop API. The provider/framework examples can age; use current course notebooks and locked project dependencies for versions and model IDs |
| `guides/04_technical_foundations.ipynb` | API/client-library basics, environment variables, networking and screenshots | Useful for understanding the API boundary, secret handling and debugging deployed/local connections |
| `guides/14_setting_up_a_project.md` | `uv`, npm, lockfiles, scripts, checks and pre-commit setup | Useful for a future separate assistant repo; it is scaffolding advice, not an instruction to copy the UnderCover repo wholesale |
| `guides/05_notebooks.ipynb` | Notebook kernels, cell execution order and output cleanup | Supports exploratory R&D; notebook state is not a reproducible test until it is run cleanly from the top |
| `guides/11_async_python.ipynb`, `10_intermediate_python.ipynb` | Async work, generators, types, Pydantic, decorators and Docker | Relevant background for provider calls, concurrency and typed tool/API boundaries; learn only as the course reaches those topics |
| `guides/02_command_line.ipynb`, `03_git_and_github.ipynb`, `06_python_foundations.ipynb`, `13_frontend.ipynb` | Operating skills for the course environment | Useful to the learner, but not unique AI architecture patterns |

The free-route guide adds a safety point with direct relevance: free model endpoints may train on prompts, so
never send confidential client data without checking the provider's data terms and the client's approval. The
repo offers free alternatives, but "free" does not mean "safe for business data".

The strong through-line is **scientific iteration and engineering hygiene**, not a universal agent recipe: test a
small hypothesis, inspect the result, constrain cost, then decide what to build. The guide's older examples of
frameworks and model endpoints should be treated as concepts; the versioned course notebooks and current
project lockfiles are the source for runnable choices.

## High-value transfers to FastAPI-Learn

| Priority | UnderCover idea | Adaptation for the shop | Why it fits / guardrail |
|---|---|---|---|
| **Very high** | Direct baseline before agent | Compare ordinary API/UI behavior, deterministic answer generation or a small tool loop with the agent on the same shop cases | Prevents adding an agent to a task that existing code handles better or more cheaply |
| **Very high** | Business rules in code; language model interprets and calls tools | Keep price, stock, order ownership, refund eligibility, attempt limits and refund settlement in the shop backend | Never trust a prompt to enforce money or access rules |
| **Very high** | Explicit tool contracts and narrow context | Give each tool typed inputs and bounded output; derive the caller and allowed order scope from authenticated request context, not model-supplied identity | The model should not choose whose order it can read |
| **Very high** | Evals before prompt iteration | Build a synthetic 25-case shop set: product facts, order status, checkout blockers, refund eligibility, ambiguity, unanswerable questions, cross-user attempts and injection | Report answer correctness, tool-call correctness, escalation/refusal correctness, cost and latency; do not claim customer validation |
| **Very high** | Durable human approval and idempotency | Use the existing refund approval saga for the admin decision. A customer-confirmed request may be created; the assistant never approves or executes a refund | A retry must not create duplicate requests or duplicate money movement |
| **High** | Authorization and least privilege | Forward the caller's token for API calls; use separate fixed tool allow-lists for shopper and admin surfaces; do not give the agent a shared superuser/service token | Match the shop's owner checks and admin gates; keep tokens out of prompts, logs and traces |
| **High** | Treat text as untrusted | Test malicious instructions in product descriptions, reviews and refund reasons; include refusals and tool-boundary tests | A screening model is defense-in-depth only. It cannot grant or deny API permissions |
| **High** | Separate system of record, context and memory | Shop API = current orders/products; versioned shop policy = retrieval context with source/owner/review date; conversation memory = optional, scoped user preference | Do not put mutable order truth into a stale memory or mix one customer's memory with another's |
| **High** | Trace and cost attribution | Record each model call, tool call, result/refusal, latency, token/cost and evaluation case with redaction | Helps distinguish model error, API error, stale context, authorization refusal and orchestration failure |
| **Medium, later** | Durable LangGraph pause/resume | Apply only if the assistant has a real multi-step job that must pause across an admin decision or process restart | The shop already owns a refund saga; the assistant should integrate with it, not duplicate it |
| **Medium, later** | MCP/context server | Add an MCP facade only when multiple clients need the same tool contract or the course task specifically teaches it | Start with the existing REST API. MCP is an interface choice, not a business capability by itself |
| **Low initially** | Swarm and parallel workers | Consider only after measurements show a real batch workload or evaluation throughput bottleneck | A shop with no live merchant traffic does not need 25 concurrent agents |
| **Low initially** | Improver / recursive self-improvement | Defer; later, allow only prompt/config proposals against frozen evals, budget limits and human approval | Never let an improver alter business rules, authorization, eval labels or its own limits |
| **Course-specific** | AgentCore deployment and Identity | Learn it in the UnderCover course; decide later if the shop assistant needs that runtime | Do not add AWS costs or infrastructure to the shop just because the course uses it |

## The most useful product lesson: do not make every feature a chat

Some shop tasks are better as ordinary UI or deterministic code:

- Checkout already computes blockers. The assistant may explain a blocker, but should not re-implement the blocker rules.
- An order page already knows which order is open. An inline “Help with this order” surface can pass that context without making the customer repeat an ID.
- Product FAQ questions are open-ended and are the clearest initial chat use case.
- Refund eligibility can be explained from order state and refund history. Creating a request is a separate write and should happen only after the customer confirms the order, amount and reason.
- Admin refund triage can draft evidence and a recommendation, but the existing admin dialog and endpoint remain the approval path.
- An operations digest is a scheduled/reporting view, not necessarily a chat agent.

Use the agent where it reduces multi-record reading or improves explanation. Keep deterministic actions in the application.

## Important mismatches and readiness gaps in the current shop plan

The shop is complete, but these details need reconciliation before implementation resumes. This report does not change either plan.

1. **Write-scope wording conflicts.** `COURSE-ALIGNMENT.md` says the assistant needs no write scope in v1. `AI-SUPPORT-PLAN.md` explicitly permits one narrow write: a customer-confirmed `POST /orders/{id}/refund-requests`. The right distinction is likely “no privileged/admin or money-moving write scope; one explicit customer-confirmed request-creation action may exist.” Resolve the wording before implementation.
2. **Refund idempotency is a planned shop change, not a current API guarantee.** The AI plan expects `Idempotency-Key`, a stored unique key, `source` and bounded `rationale`. The current `RefundRequestCreate` schema accepts only an optional reason; the route does not accept an idempotency key, and the model has no assistant source/rationale fields. The partial unique index prevents two active requests, and a two-attempt cap exists, but those do not provide the plan's same-key retry contract after an ambiguous timeout. Add that work to the resumed integration plan or explicitly design a safe read-after-timeout reconciliation path before giving the assistant a write tool.
3. **Status endpoint shape differs.** `AI-SUPPORT-PLAN.md` names `GET /orders/{id}/refund-requests/{rid}`. The current route is `GET /orders/{id}/refund-requests`, returning the caller's requests for the order; there is no per-request `/{rid}` route. Decide whether collection lookup is sufficient or whether the app should add a request-specific read.
4. **Do not assume the shop's current database URL/lifecycle is ready for an assistant service.** The shop preview and isolated test databases are local Compose data; the assistant plan intentionally uses a separate database/repository. Revisit deployment, backups, retention and secrets as part of the course's runtime/security learning, not by sharing the shop database.
5. **The course's sample data is not shop data.** Do not reuse claim records, policy wording, handler labels, evaluation answers or student-contributed notebooks/code as shop fixtures. Build synthetic shop cases and label them as synthetic.

## What not to copy or overgeneralize

- **Claim adjudication authority.** UnderCover's agent can approve, decline or refer a claim; the shop assistant must not approve or execute a refund.
- **The course's business data and answer keys.** They are domain-specific, and the answer keys are deliberately held away from the product agent. Create independent shop fixtures and labels.
- **Every framework and service.** UnderCover uses LangChain, LangGraph, Langfuse, Supabase, MCP, AgentCore and several SDKs because its course increments teach them. The shop should adopt a component only when its use case and evaluation justify it.
- **Swarms as a default.** Parallelism increases cost, rate-limit pressure and recovery complexity. It must solve a measured bottleneck.
- **Memory by default.** Personal memory adds retention, deletion, consent and cross-user-isolation obligations. Start stateless unless evals show a benefit.
- **Model screening as the security mechanism.** The Week 3 classifier check is useful defense-in-depth but can miss rephrased attacks or produce false positives. API authorization, fixed tool scope, input handling and human approval must still hold if the check fails.
- **AgentCore Runtime or AWS resources without a course task and cost plan.** The course explicitly contains paid deployment labs; never provision or deploy resources just to mirror its reference branch.

## Where “prompt engineering” fits

The course does not say prompts are useless. It puts them in a larger system:

- Instructions state the goal, the authoritative sources and the required output.
- Context selection decides what the model can see.
- Tool schemas constrain the operations the model can request.
- Code owns fixed ordering, policy arithmetic, access checks, retries and approvals.
- Persistent state and idempotency make work recoverable.
- Evals show whether the system works; traces explain a run.
- Human review handles consequential judgment and changes.

The practical lesson is not “write a better prompt for every failure.” First classify the failure: missing context, incorrect business logic, bad tool schema, permission gap, workflow/state bug, model reasoning error, or poor evaluation. Only the last category is primarily a prompt/model problem.

## Recommended path after the course

Do not implement the shop assistant now. The course-first decision is recorded in `FastAPI-Learn/COURSE-ALIGNMENT.md`.

When the learner returns:

1. Review the UnderCover lessons they actually completed; separate ideas they tested from ideas they only saw in the reference implementation.
2. Revisit `FastAPI-Learn/AI-SUPPORT-PLAN.md` and the mismatches above. Do not assume this report supersedes the plan.
3. Pick one narrow use case. Recommended first comparison: “Where is my order?” (read-only, caller-owned) versus a deterministic page/API explanation. Decide whether an agent improves the result.
4. Write the synthetic eval set before prompt tuning: question, shop state, expected sources/tool calls, expected answer/refusal, authorization condition and severity of an error.
5. Start with read-only product/order tools, with the caller's token and no service account. Add retrieval over a small, sourced shop-policy document only if cases require it.
6. Add customer-confirmed refund-request creation only after the idempotency/status contract is reconciled. Keep approval, provider calls, cancellation of paid orders and price/stock changes outside the assistant's tool set.
7. Consider durable graph state only when a measured use case needs a pause/resume. Consider memory, swarms, self-improvement and cloud runtime later, each with its own eval and cost gate.
8. Re-run the shop's CI and isolated suites for every integration change. Keep the assistant in a separate repository unless a deliberate architecture decision changes that boundary.

## Source map

**Official course materials:** the required project docs, course guides and product briefs were read. I inventoried
all 32 week notebooks. For 14 AI/architecture notebooks, I inspected markdown and statically indexed code imports,
definitions and key framework calls; I did not review every code cell line by line or execute cells. For the
remaining notebooks, I inspected headings and used the course guides for content. No notebook outputs were used.

- `/home/peet/Projects/undercover/AGENTS.md`, `README.md`
- `docs/SPEC.md`, `TECH_STACK.md`, `CODE_STANDARDS.md`, `PROCESS.md`, `BRAND.md`, `STATUS.md`
- `guides/for_agents/AGENT_COURSE_GUIDE.md` and `AGENT_GUIDE_WEEK1.md`, `WEEK2.md`, `WEEK3.md`
- `labs/week1day2.ipynb`, `week1day4.ipynb`, `week1day5_lab1.ipynb`, `week1day5_lab2.ipynb`
- `labs/week2day1.ipynb` through `week2day5.ipynb`
- `labs/week3day2_lab1.ipynb`, `week3day2_lab2.ipynb`, `week3day3.ipynb`, `week3day4_lab1.ipynb`, `week3day4_lab2.ipynb`, `week3day5_lab1.ipynb`
- The eight `labs/*product_*.md` briefs

**Reference implementation examined read-only:** `origin/week3day5-end` (`6d50052`), especially:

- `agent/harness.py`, `tools.py`, `dispatcher.py`, `improver.py`, `screening.py`
- `agent/routes.py`, `direct.py`, `gateway.py`, `context_tools.py`, `memory.py`
- `agent/copilot/graph.py`, `tools.py`, `turns.py`, `criteria.py`, `entrypoint.py`
- `backend/scoring.py`, `judge.py`, `verdict.py`, `spending.py`, `agent_work.py`, `conversations.py`
- `agent/tests/test_boundaries.py`, `test_screening.py`, `test_dispatcher.py`, `test_improver.py`, `test_copilot.py`, `test_copilot_pause.py`

**Shop comparison:** `FastAPI-Learn/AI-SUPPORT-PLAN.md`, `COURSE-ALIGNMENT.md`, `backend/app/api/routes/orders.py`, `backend/app/refunds/{models,schemas,service}.py`.

The community-contributions folder contains many student artifacts and was not treated as an authoritative part of the course's product design. The repo has no `LICENSE` file on `main` or `week3day5-end`, so this report summarizes ideas and references paths; it does not reproduce course code.

## Bottom line

**Follow the course first.** Later, transfer its measured engineering patterns to the shop: baseline before agent, narrow API tools, code-enforced business rules, evals, durable human approval and strong data boundaries. Keep the shop assistant's authority lower than UnderCover's claim agent. Do not copy its code or assume every course technology belongs in the shop.
