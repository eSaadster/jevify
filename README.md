# Jevify

A prompt for investigating what Jev could make possible in an existing project. Paste the prompt below into your coding agent while it is working in your project.

For better results, install the [TypeSafe agent skill](https://docs.typesafe.ai/agent-skill) first. It gives your agent current context on the API, the question types, and the patterns, and it stops agents from inventing request fields:

```bash
# Claude Code
claude plugin marketplace add typesafe-ai/skills
claude plugin install typesafe@typesafe-ai

# Other agents
npx skills add typesafe-ai/skills --skill typesafe-ai
```

The prompt was last checked against the docs for Jev 1.14 (`jev-1.14.0`, released October 14, 2026). It tells the agent to confirm current details itself.

---

I want you to deeply investigate what **Jev, TypeSafe’s structured decision model, could make possible in this project**.

My hypothesis is that this could be a big deal. It may substantially reduce cost and latency for work we already do. More interestingly, it may make semantic judgments cheap and fast enough to use throughout the application—in places where calling an LLM previously seemed too slow, expensive, or cumbersome to consider.

Take that possibility seriously. Be ambitious about what we could build and rigorous about what the evidence supports.

**Start by reading these sources and inspecting this project:**

- [TypeSafe introduction](https://docs.typesafe.ai/introduction)
- [How to build with TypeSafe](https://docs.typesafe.ai/concepts/how-to-build-with-system-one)
- [Typed decision primitives](https://docs.typesafe.ai/primitives): Choice, Score, Noul, and Box, plus [structured questions](https://docs.typesafe.ai/primitives/advanced)
- [Confidence](https://docs.typesafe.ai/confidence) and [Patterns](https://docs.typesafe.ai/patterns)
- [Images](https://docs.typesafe.ai/images)
- [Models, pricing, context limits, and rate limits](https://docs.typesafe.ai/models) and the [model changelog](https://docs.typesafe.ai/changelog)
- [Model jaggedness](https://docs.typesafe.ai/model-jaggedness): known failure modes
- [Use-case map](https://docs.typesafe.ai/concepts/use-case-map), [cookbooks](https://docs.typesafe.ai/cookbooks), and [demos](https://docs.typesafe.ai/demos)
- [API reference](https://docs.typesafe.ai/api), [request rules and errors](https://docs.typesafe.ai/api/errors), and the [client SDKs](https://docs.typesafe.ai/sdk) (Python and JavaScript/TypeScript)
- [Integrations](https://docs.typesafe.ai/integrations) with LangChain, Pydantic AI, and DSPy
- [Documentation index](https://docs.typesafe.ai/llms.txt)
- [Jev architecture investigation](https://archerhume.com/posts/jevs-architecture-unmasked)—use this to generate hypotheses; its architectural deductions are not verified implementation details.

Follow relevant documentation links to verify current models, pricing, limits, batching behavior, and integration options. When a cookbook solves a problem close to one in this project, read it: cookbooks often show a better decomposition than a generic classifier. Separate vendor claims, independently measured results, and your own hypotheses.

The documented interface evaluates a shared state against multiple typed questions. Understand this model before proposing integrations:

- **Four question types.** Choice picks one option from a set. Score rates the state against ordered levels. Noul returns the probability that a yes/no statement is true. Box finds where something is in an image and returns its four edges as fractions of the image's size. Choice and Score answers include per-option probabilities and a `confidence` value. Box answers include `confidence`. Noul answers are the probability itself.
- **Independent questions.** Questions in one request are evaluated in parallel and in isolation against the same state. One answer is never context for another, and application code combines them. A real dependency needs a second request.
- **Many questions per request.** There is no limit on the number of questions, only on size: by default 64k tokens per request (state plus all questions) and 32k per question (state plus one question). The `TypeSafe-Danger-Zone-Long-Context: true` header raises both limits to 262k. The docs recommend asking speculative questions in the same request and letting code ignore the answers it does not need.
- **Structured inputs.** The state can be text, JSON, or an array of text values. Question `instructions`, Choice options, Score levels, and Noul criteria also accept JSON objects and arrays, so a taxonomy, schema, or database row can go in without being flattened into a prompt string.
- **Images (experimental).** PNG and JPEG images can go in the state, in a question's instructions, or in its criteria. They need the `TypeSafe-Danger-Zone-Images: true` header. TypeSafe calls images and Box "dreamer-ready": fine for prototypes, but the format, answers, and accuracy may change between releases. Jev does not natively accept audio or video yet.
- **Pricing.** Billing is per input token, and output tokens are free. Check the [Models](https://docs.typesafe.ai/models) page for the current price, and for the per-organization rate limits in tokens and requests per second.
- **Versions.** `jev-latest` and `jev-preview` are aliases that move when a new release ships. Each response names the versioned model that answered. Thresholds tuned on one version should pin that version's ID.
- **Customization.** Jev is not fine-tuned per customer. Domain knowledge goes in the state and in each question's instructions and criteria.

The broader idea I want you to explore is **using language understanding as a routine computational operation**. Read text or application state, evaluate many specific properties, and use those results directly in software. Think about the input-processing side of language models without assuming Jev exposes an encoder, embeddings, or arbitrary internal representations.

**1. Understand what this project is trying to accomplish.**

Inspect the actual code, architecture, data flows, prompts, tests, and available performance evidence. Identify the user outcomes that matter.

Find where we currently:

- Spend money or time on model calls.
- Generate text only to parse it into a decision.
- Repeatedly process the same context.
- Serialize judgments that could be independent.
- Use brittle rules because semantic understanding seemed impractical.
- Rely on manual review, coarse categories, sampling, or delayed batch processing.
- Handle images, screenshots, scans, or camera frames that only a person or an expensive vision model currently looks at.
- Run extraction, OCR, or another model whose output nobody checks field by field.
- Truncate or chunk long documents, transcripts, or records to fit a model call.
- Discard information or limit coverage to stay within a budget.

Tie observations to concrete files and execution paths. Do not assume the project needs existing LLM calls to benefit.

**2. Reconsider the design from first principles.**

Ask: **If many useful semantic judgments were affordable within our application’s response-time budget, what would we design differently?**

Explore three kinds of opportunity:

- **Direct savings:** perform existing work with less cost or latency at acceptable quality.
- **Better outcomes:** improve coverage, relevance, reliability, or responsiveness within the same budget.
- **New capabilities:** enable useful behavior we currently do not attempt.

Give the third category substantial attention. Look beyond replacing individual model calls. Consider whether we could evaluate every event instead of sampling, assess many candidates or dimensions at once, react while a user is interacting, continuously reassess changing state, or combine fast judgments with slower reasoning in a better overall workflow.

Those are starting points. Develop ideas specific to this project rather than repeating a generic feature list.

Look at the patterns TypeSafe documents and ask where each one fits this project: speculative fan-out, screening with a Noul before an expensive step, a companion Noul that says when no Choice option fits, routing by probability or confidence, and composite scoring with weights kept in code. Also consider Jev as a checker on other models (verifying LLM answers, citations, or extracted fields and escalating only when a check fails), as a reranker over a cheap shortlist, and as a gate on agent tool calls.

Explicitly identify assumptions in the current architecture that exist because semantic computation was expensive. Explain which could change and what user-visible benefit follows.

**3. Make the strongest opportunities concrete.**

For each serious candidate, specify:

- The user problem and current behavior.
- The exact integration point and available input state.
- The specific questions Jev would answer and the appropriate primitives (Choice, Score, Noul, or Box), and whether images, structured criteria, or long context are needed.
- Which questions can share a request and which genuinely depend on earlier results.
- How ordinary code would consume the answers.
- What still requires generation, deeper reasoning, retrieval, or deterministic logic.
- The expected benefit, implementation effort, and most consequential failure mode.

For the top candidates, include representative request shapes and consumer pseudocode grounded in the current API.

Do not hide a complex reasoning task inside a vaguely worded classification question. Show that the proposed decomposition preserves the information needed to make a good decision.

Respect the documented [jagged edges](https://docs.typesafe.ai/model-jaggedness). Keep arithmetic, counting, and date comparison in code. Turn extraction into a Choice over candidates found by regex, a parser, or a generative model instead of asking Jev to produce a value. Send only the state each question needs, because irrelevant context lowers accuracy. Write instructions literally, with boundary cases in the criteria. Do not use Jev to generate text.

**4. Test the economics and performance assumptions.**

Estimate the complete workflow, including preparing inputs, network overhead, question tokens, downstream calls, retries, fallbacks, and mistakes that create extra work.

Distinguish lower latency per request from lower end-to-end latency. Identify the critical path. Do not assume that more questions are free, that batching scales indefinitely, or that provider-side parallelism eliminates client-visible costs. Account for the context limits, rate limits, image payload size (requests are capped at 32 MiB), and the extra latency and possible accuracy loss of long-context requests.

Compare against the current implementation and credible simpler alternatives: deterministic code, caching, embeddings, conventional classifiers, or smaller generative models where appropriate.

When measurements are unavailable, provide explicit assumptions, plausible ranges, and break-even conditions. State what would have to be true for each proposal to be worthwhile.

**5. Design an evaluation that could prove us wrong.**

For the strongest opportunities, define:

- Representative inputs and held-out cases.
- Baselines and task-level success criteria.
- Relevant quality metrics, including asymmetric costs of false positives and false negatives.
- End-to-end cost, latency distributions, and throughput under realistic load.
- Tests for ambiguity, missing evidence, adversarial input, and sensitivity to question wording, Choice option order, or batch composition.
- How thresholds, abstention, and fallback behavior would be validated.
- Clear go/no-go criteria.

Treat returned probabilities and confidence values as signals whose calibration needs testing on our workload. Decide which number each decision acts on: the docs suggest the Noul value or `probabilities[choice]` for most decisions, and note that `confidence` is often not the number to act on (for a Choice it is computed from the top probability, so it adds no second check). Pin a versioned model ID for any threshold you tune. Hold experimental image and Box features to a higher bar before anything depends on them in production.

If credentials, suitable data, and an established experiment budget are available, run a small bounded experiment. The [Playground](https://console.typesafe.ai/playground) is useful for trying question wording before writing code. Otherwise, produce a runnable evaluation plan and clearly identify what remains unmeasured. Continue the analysis without inventing results.

**6. Deliver a recommendation we can act on.**

Produce:

- A concise assessment of how consequential this could be for this particular project.
- A ranked opportunity table separating savings, quality improvements, and new capabilities.
- Detailed designs for the three strongest opportunities—or fewer if only fewer survive scrutiny.
- A first-principles sketch of how you would design the relevant parts of this product today with this capability available.
- The smallest experiment that would resolve the most important uncertainty.
- Ideas you rejected and the evidence or reasoning behind rejecting them.

Be explicit about what you inspected, what you measured, and what remains hypothetical. Keep exploration separate from production changes.

I want a serious investigation with imagination. Find the opportunities our existing architecture makes easy to overlook, then show which ones hold up.