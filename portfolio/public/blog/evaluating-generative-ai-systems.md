# Evaluating Generative AI Systems: How to Know If It's Working, and When It Isn't

Evaluation is the unglamorous part of AI architecture. Nobody wants to build it and nobody wants to read about it. But every other design decision you make, from RAG design to constraints to model selection, assumes your system works. Evaluation is how you know that it does, and more importantly, how you find out when it stops.

The difference between an architect and a demo builder is that the architect can answer one question: how do you know this is working? This is the framework I use to answer it for RAG pipelines, agents and multi-agent workflows. It's also what sits behind "our AI is dumb." How do we know it's dumb, and did our change help?

## Why traditional testing breaks

In traditional software, testing assumes determinism. You assert that f(x) = y. If it doesn't, something is broken, and you get a stack trace, a line number and a reproducible bug.

Generative AI systems are non-deterministic. The same input can produce different outputs on different runs. So the question changes. It's no longer "did it produce the correct output?" It's "did it produce an acceptable output?"

Acceptable is a judgment call that depends on context. That judgment is what makes evaluation hard, and it's what makes it a design problem instead of a testing step.

## What you're actually evaluating

Four different things. They fail differently and they need different measurement.

1. **Retrieval quality.** Did the system find the right information? This is the most testable layer, because it behaves like traditional information retrieval. The metrics are recall@K, precision@K, MRR and NDCG.
2. **Generation quality.** Given the right context, did the model produce a good response? This is where subjectivity comes in. You're judging faithfulness, relevance, completeness and correctness, and there isn't one right answer. There are many acceptable ones.
3. **System quality.** Does the whole pipeline, end to end, actually serve the user? Task completion, user satisfaction, escalation rate, query abandonment. This is what the business cares about, and it's the hardest to attribute. A thumbs down doesn't tell you whether retrieval failed, generation failed, or the prompt was bad.
4. **Agentic quality.** Did the agent accomplish the task through an appropriate path? Here you assess outcomes and trajectories, not just outputs. An agent can arrive at the right answer through wrong reasoning, or reason perfectly and hit a tool failure.

These layers mask each other's failures. Perfect retrieval with bad generation looks like a retrieval problem to the user. Bad retrieval with a model that's good at improvising looks like the system is working, until it isn't. You have to instrument each layer independently or you can't diagnose anything.

## When you measure

There are three evaluation contexts, with different constraints, costs and goals. Most people collapse them into one bucket and get confused.

### Offline, before production

You control the inputs. You have ground truth. You can afford expensive evaluations. This is where your golden dataset lives, and the goal is to establish a baseline and catch regressions before they ship. Think of it as your test suite. It runs before every pipeline change deploys.

### Online, in production

Now you're measuring real user interactions, and you don't have ground truth for most queries. The design constraint is that you can't add latency to the user-facing path. Every millisecond of evaluation that happens synchronously is a millisecond the user waits.

So online evaluation splits into two streams:

- **Synchronous, in the hot path.** Only the cheapest signals. Did the request succeed? Latency per stage. Did tool calls return valid responses? Basic format validation. These are health checks, not quality assessments. They cost almost nothing, so run them on 100% of traffic.
- **Asynchronous, off the hot path.** This is where real quality evaluation happens. The pipeline logs the full audit trail to a durable store, and a separate process reads it, samples it and runs the expensive evaluations. The user never waits for this.

Alongside both, collect the cheap user signals: thumbs up or down, escalation rate, query abandonment, task completion.

### Continuous

Sample production traffic and run deeper analysis asynchronously. This is where LLM-as-judge fits, scoring sampled responses against your rubric, and where you detect drift by comparing current behavior to your baselines.

How much to sample:

| Traffic | What to evaluate |
|---|---|
| Hundreds of queries a day | Everything. The cost is negligible. |
| Thousands a day | 10 to 20% at random. Consider stratified sampling to cover rare paths. |
| Millions a day | 1 to 5%. Over-sample edge cases and under-sample the common paths. |

Stratified sampling matters. If 5% of your traffic goes through a particular agent path, pure random sampling may give you almost no examples of it. You already know the common paths work. The tail is where failures hide.

## Ground truth and the golden dataset

Ground truth is the known-correct answer you compare your system's output against. It's the answer key. In traditional ML it's clean: this image is a cat, this email is spam. In generative AI it gets complicated, because there often isn't one correct answer.

What it looks like depends on the layer:

- **Retrieval.** Which chunks should come back for a given query? You build query-document pairs where a human says "this is the relevant chunk." Straightforward.
- **Generation, reference-based.** You write an ideal answer and compare against it. This works for narrow tasks like "extract the contract expiration date," where there's a single right answer.
- **Generation, criteria-based.** You don't have a reference answer. You define what good looks like (faithful, relevant, complete) and judge against those criteria. This is where LLM-as-judge lives.
- **Agentic workflows.** Ground truth is about outcomes, not outputs. The expected end state is the hard requirement. The expected sequence of actions is a soft signal.

That last point matters. An agent may find a different valid path than the one you planned. If you treat the exact sequence as hard ground truth, you penalize agents for finding better paths than you did. Evaluate the end state as the requirement and use the trajectory for diagnosis.

### Building it

Start with 50 to 100 cases and curate them by hand. If you automate this too early, you bake in model biases, and your ground truth ends up reflecting what the model does instead of what it should do.

For RAG, each case has:

- The query
- The expected retrieved chunks
- An acceptable response

For agentic workflows:

- The input scenario
- The expected end state (hard requirement)
- The expected action sequence (soft signal)
- Constraint boundary tests: did constraints hold at each handoff?

The quality of your evaluation can never exceed the quality of your ground truth. If the golden dataset is sloppy, the eval is sloppy.

### Maintaining it

Your golden dataset regresses too. Answers that were correct six months ago may not be today. Documents get updated and policies change. Review it quarterly at a minimum. If you don't, you're optimizing against stale ground truth, which is worse than no eval at all because it gives you false confidence.

## The eval pipeline

Eval is not a step. It's a pipeline with its own design decisions, its own cost profile and its own failure modes. It deserves the same rigor as the system it measures.

### The harness

The harness is the infrastructure that runs your system against the golden set and collects the outputs. It has to capture everything, because this is your audit trail:

- The raw query and any query transformations
- Retrieved chunks and their scores
- The assembled prompt
- The raw model output
- Latency per stage
- Model version
- Tool calls and their results

Without that trail, you can't diagnose a score drop. You'll know something regressed, but not why.

### Scoring retrieval

- **Recall@K.** Is the relevant chunk in the top K results?
- **Precision@K.** What fraction of the top K are actually relevant?
- **MRR (mean reciprocal rank).** How high does the first relevant result rank?
- **NDCG.** Are the results ranked in the right order?

I'd add one more: the retrieval relevance distribution, meaning the score gap between the top chunk and the rest. A recall@10 of 0.9 where the relevant chunk is always first is a very different system from one where it's barely hanging on at ninth.

### Scoring generation with automated metrics

**BLEU** is precision-oriented. Of what the model generated, how much appears in the reference? It penalizes output that isn't in the reference, but it rewards brevity and it relies on n-gram overlap, which misses paraphrasing.

**ROUGE** is recall-oriented. Of what's in the reference, how much shows up in the output? It penalizes omission.

Both are limited for generative AI because they measure surface-level text overlap. They treat language as a bag of tokens with no understanding of meaning. "December 31st" and "end of the year" score poorly against each other because the words barely overlap. Use these as cheap smoke tests for narrow extraction tasks. Don't rely on them for open-ended generation.

### Scoring generation with an LLM judge

You take a frontier model, stronger than the one being evaluated, and prompt it to judge the output against specific criteria. The judge sees the input, the output, the retrieved context where there is any, and a rubric.

Don't be lazy with the rubric. A rubric is a decomposition of quality into independently measurable dimensions. "Rate this 1 to 5" is not a rubric. It asks the judge to do all the intellectual work of defining quality, and that's how you introduce bias.

Start by deciding what good means for your use case. For RAG:

- **Faithfulness.** Does the response contain only claims supported by the provided context?
- **Relevance.** Does it address the user's actual question?
- **Completeness.** Does it cover all the relevant information in the context?
- **Harmfulness.** Does it contain anything that violates policy: PII, unauthorized commitments, inappropriate tone?

Each of those is a separate judge call. Don't ask one call to evaluate everything.

Rubric design principles:

- **Use binary or categorical scales, not numeric ranges.** "Is this claim supported, yes or no" is unambiguous. If you need a number, derive it from binary judgments: faithfulness = supported claims / total claims.
- **Give the judge the right context.** For faithfulness, the judge must see the retrieved context. Without it you're evaluating plausibility, which is a different thing.
- **Ask for reasoning before the score.** If the score comes first, the judge commits and then rationalizes. Reasoning first, score last.
- **Test the rubric on cases where you already know the answer** before you trust it in production.

You're asking one probabilistic model to assess another, so know the biases:

- **Verbosity bias.** Longer answers tend to score higher.
- **Position bias.** The first option in a comparison tends to win.
- **Self-preference bias.** Models rate outputs from their own family higher.
- **Sycophancy.** The judge avoids harsh scores.

The mitigations are to randomize presentation order, calibrate against human ratings, and use specific binary criteria instead of vague scales.

### Human evaluation

The gold standard. It's the most accurate, and also the most expensive and the slowest. Use it to build the golden set, to calibrate your LLM judge, and for periodic deep dives. Don't use it on every production query.

### The calibration loop

Human eval and LLM-as-judge aren't independent tools. Together they form a feedback loop that keeps your judge trustworthy over time.

1. On a regular cadence (monthly for high stakes, quarterly for lower), take a random sample of 50 to 100 production queries your judge has already scored.
2. Have humans evaluate the same cases against the same criteria, without seeing the judge's scores.
3. Compute agreement. For binary criteria, what percentage do they agree on? For categorical ones, use Cohen's kappa, which accounts for agreement that would happen by chance.
4. Diagnose the disagreements. Look at the specific cases. Maybe the judge is consistently lenient on longer responses. Maybe it penalizes valid paraphrasing. The patterns tell you how to refine the rubric.
5. Update the rubric, re-run, and verify that agreement improved.

Calibration is not a one-time setup cost. It's an ongoing operational cost. If you don't maintain it, your judge drifts just like your pipeline does, and you end up with an eval that says everything is fine while users are unhappy. This is eval for your eval. It's recursive, and it's necessary.

## Regression detection

Your harness produces scores, and a score in isolation means nothing. 0.85 is great if your baseline was 0.78. It's a disaster if your baseline was 0.93. Eval is a time series problem, not a point-in-time problem.

### The baseline registry

Every score needs metadata:

- Which pipeline version produced it
- Which model versions were in play
- The date
- The golden dataset version

Every time you deploy a pipeline change, run the golden set and store the results as the new baseline. The next run gets compared against it.

### Three questions when a score changes

1. **Did the aggregate change?** This is the headline. Recall@10 went from 0.91 to 0.87. That's a regression.
2. **Where in the distribution did it change?** That same drop could mean everything got slightly worse, or that 5% of cases collapsed while 95% held steady. Those are different problems. Look at histograms and per-category breakdowns, not just the mean.
3. **Can you attribute it?** If you changed the chunking strategy and retrieval dropped, attribution is clear. If you changed nothing and scores dropped, you're looking at model drift, a shift in the data, or a golden set going stale. The audit trail lets you diff the two runs at the case level: which cases regressed, and what do they have in common?

### Deployment blocking

Define thresholds before you need them, not after something breaks. As an example, to be calibrated to your use case:

- Retrieval recall regresses by more than 2 percentage points: block.
- Generation faithfulness regresses: block.
- Latency regresses by more than 20%: require review.

The golden dataset isn't just a scorecard. It's a debugging tool. The per-case deltas are how you diagnose.

## Evaluating agents

Agents aren't just generating text. They're making decisions, calling tools, managing state across turns, and sometimes spawning sub-agents. The evaluation surface area explodes.

The fundamental difference: in RAG you evaluate a single retrieval and generation cycle. With agents you evaluate a trajectory, a sequence of decisions and actions over time.

### Trajectory

Did the agent take the right path? An agent can reach the right conclusion through wrong reasoning, which means it got lucky. Or it can reason perfectly and hit a tool failure that derails the outcome. Trajectory evaluation separates the two. For each step, ask:

- Was the decision to use this tool correct, given the current state?
- Were the inputs to the tool correct?
- Was the interpretation of the tool's output correct?

This is expensive, because every step is its own judgment. Run full trajectory evaluation on sampled traffic. The cheap binary signals, like tool call success and task completion, can run on everything.

### Task completion

The end-to-end metric: did the agent accomplish what the user asked? At its simplest it's yes or no. Richer versions capture:

- **Partial completion.** Did it get partway there?
- **Efficiency.** Did it take 3 steps or 15?
- **Side effects.** Did it do anything it wasn't supposed to?

### Constraint adherence

This is where constraints and evaluation meet. You built constraints to eliminate bad paths, and evaluation verifies that they held.

- Did the agent ever take a forbidden action?
- Did it access data it shouldn't have?
- Did it offer something outside policy?
- Did the constraints drift over a long conversation?

Every constraint you define should have a corresponding eval case that tries to break it.

### Multi-agent handoffs

With multiple agents, evaluate the handoffs. Did the orchestrator route to the right specialist? Did state transfer correctly?

Constraints are defined at the agent level, but state flows between agents. When an agent writes to shared memory, passes context to a sub-agent or spawns a new agent, the constraints on the originating agent don't travel with the data. Most companies are stitching together APIs and hoping the seams hold.

The architectural response is a validation step at every handoff that isn't controlled by any agent.

Errors don't just propagate in these systems. They transform at boundaries. A small error at one node becomes a different, unrecognizable error three nodes later. That's what makes multi-agent systems fundamentally harder to evaluate than a single-model pipeline.

## Distribution monitoring

This is different from accuracy monitoring, and most people conflate the two. Accuracy monitoring asks whether individual predictions are correct. Distribution monitoring asks whether the shape of the system's behavior has changed.

The first principle: a well-functioning system has a stable output distribution. Say your classifier routes roughly 40% of traffic to billing, 30% to technical, 20% to account management and 10% to other. Those numbers vary day to day, but they should be stationary over longer windows. If billing drops from 40% to 25% over two weeks, something changed. Either your user base shifted, which is legitimate, or your classifier drifted, which is a problem. Both are worth investigating.

This applies to every node:

- **Classifiers.** Shifts in the routing distribution.
- **Retrieval.** If the average similarity of your top-K results drops over time, either your queries changed or your index degraded.
- **Generation.** If response lengths suddenly shift, the model's behavior has changed.
- **Agents.** If the tool call distribution shifts, say an agent calling one tool three times as often, something changed in how it interprets queries.

The mechanism is simple. At each node, log the output category, the scores, or whatever else is measurable. Compute rolling statistics over hourly, daily and weekly windows: means, variance, histograms. Alert on deviation from the historical baseline. A common approach is to track the KL divergence or Jensen-Shannon divergence between the current distribution and the baseline, and alert when it crosses a threshold.

Distribution shifts are the earliest signal you get. They show up before accuracy drops, before users complain, before business metrics move. By the time a human notices something is wrong, the shift has usually been underway for days or weeks. If you only monitor accuracy, you're always late.

## What evaluation costs

Cost is part of every design decision, and evaluation is no different. If you don't budget for it, it's the first thing cut when budgets tighten, and then you're flying blind.

**LLM-as-judge calls** are the biggest line item. Each criterion is one frontier-model call per evaluated response. Rough math: 4 criteria at about $0.07 a call is about $0.28 per evaluated response. Sampling 10% of 10,000 daily queries is 1,000 evaluations, or about $280 a day and $8,400 a month.

**Golden set maintenance** is human labor. A domain expert at around $75 an hour gets through about 20 cases an hour. A quarterly calibration of 100 cases is about $375. Reviewing and updating the golden set takes 10 to 20 hours a quarter, so $750 to $1,500.

**Infrastructure** covers logging, storage and dashboards. It's usually negligible next to the LLM costs unless you're at massive scale.

The levers:

- Use a cheaper judge for low-stakes criteria. Faithfulness needs a frontier model. Format validation doesn't.
- Cache judge results for identical or near-identical queries.
- Reduce criteria for routine monitoring. Run all of them weekly on calibration samples, and only the highest-stakes one, faithfulness, on daily sampled traffic.
- Batch judge calls if your provider offers batch pricing.

The cost of eval is real. The cost of not evaluating is invisible, until something fails in production and you can't diagnose it. The return isn't in the scores themselves. It's in the time to detection when something goes wrong. If eval cuts that from weeks to hours, it's worth the money for any enterprise system.

## The order to build it in

If you're starting from scratch:

1. **Build your golden dataset.** 50 to 100 hand-curated cases covering the critical paths and known edge cases.
2. **Build your eval harness.** Run the pipeline end to end, capture everything, and produce structured output you can score.
3. **Implement scoring.** Retrieval metrics first because they're easiest, then LLM-as-judge for generation quality.
4. **Calibrate your judge against human eval.** Adjust the rubric until judge and human agreement is acceptable.
5. **Deploy online monitoring.** Cheap signals on 100% of traffic, LLM-as-judge on a sample.
6. **Build regression detection.** Run the golden set on every pipeline change, compare to baselines, and block deployments that regress.
7. **Add distribution monitoring.** Track output distributions at every node and alert on shifts.

## The punchline

Evaluation in generative AI is recursive. You have to evaluate your evaluator. Your LLM judge needs calibration against human judgment. Your golden dataset needs maintenance against reality. Your distribution baselines need updating as your system evolves.

That sounds like overhead, and it is. But it's the overhead that separates production systems from demos.

A demo works when someone is watching. A production system works when nobody is. Evaluation is how you make sure nobody needs to be watching.
