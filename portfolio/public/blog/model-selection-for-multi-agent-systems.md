# Model Selection for Multi-Agent Systems

Most people treat model selection like buying a car. Compare specs, read benchmarks, pick the best one. That works when you have one model doing one thing. It falls apart in a multi-agent system, where different nodes have fundamentally different requirements.

You're not shopping for a model. You're designing a topology.

Imagine hiring a person for each part of your workflow. A receptionist doesn't have to be Einstein, but they need to respond fast and be affordable to hire. A developer can be slower, but should be smarter and will cost more. You'd make each hire based on what that seat needs. Model selection works the same way, one node at a time.

## Classify the pipeline first

Before you touch a model, ask two questions.

**What are the distinct cognitive tasks?**

- Intent classification
- Knowledge retrieval
- Synthesis and reasoning
- Action execution

**Where does each task boundary end?** This is a hard architectural decision. If the boundaries are too coarse, you have frontier models doing classifier work and wasting money. If they're too fine, you pay latency overhead on every handoff. There's no formula. But if your frontier model is classifying intents, your boundaries are too coarse. If you have 12 handoffs per request, they're too fine.

## The trilemma

Every node in your pipeline trades between cost, latency and capability. You can't maximize all three. The important part is that they don't trade off the same way for every task. A classifier and a reasoning engine have completely different optimal points.

### Cost is not price per token

The naive model is that smart means expensive and dumb means cheap. In reality, a cheap model that fails often and needs retries or human intervention can cost more than a frontier model that gets it right the first time.

At scale, the biggest cost driver is token volume, not per-token price. A verbose mid-tier model that outputs three times the tokens can cost more than a well-prompted frontier model on the same task.

```text
cost = (input tokens × input price + output tokens × output price) × volume × retry rate
```

### Latency is two numbers

Time to first token and total generation time matter differently depending on the node.

- For a classifier, you care about the total round trip. Every millisecond counts.
- For a customer-facing generation node, time to first token matters more, because you can stream. The user perceives the system as fast even if the full response takes longer.

Batching changes the math. If a node doesn't need a real-time response, you can process overnight through a batch API at roughly half the cost, and that changes which model is worth it for that node.

Watch for the rate limit trap too. If a high-volume node hits your provider's throughput ceiling, you run into a scaling wall before cost ever becomes the problem. That can push you toward open-weight or self-hosted models for throughput reasons, not data sensitivity.

### Capability goes beyond the obvious

Reasoning depth, context window and domain fit are the obvious dimensions. The less obvious one: capability isn't only what the model can do. It's how the model behaves under your specific constraints.

### How it plays out by task

| Task | Example | What it needs |
|---|---|---|
| Routing and classification | "Is this a billing question or a technical question?" | Low latency and near-zero cost. The capability ceiling is low. A frontier model here is wasted money. |
| Complex reasoning | "Synthesize these policy documents and recommend actions with citations." | High capability, and the cost that comes with it. It can tolerate latency. |
| Generation | "Write a summary of this claim status." | Moderate capability, tight latency if it's customer-facing. Tone and instruction-following matter more than raw intelligence, so a well-prompted mid-tier model often wins. |

## The roster

Four tiers, and each one exists for a reason.

**Frontier model.** The top model from a major lab. Use it for reasoning and orchestration: high-stakes synthesis, complex multi-step logic, decisions that propagate downstream. This is your most expensive node and should be your least called. The reasoning is simple: the cost of a bad decision downstream outweighs the inference cost many times over.

**Mid-tier model.** Generation tasks that touch users. Fast enough, smart enough, and cost-effective at volume. This is where most of your token budget goes, so small per-token savings multiply.

**Small, fast model or classifier.** A small general model or a fine-tuned classifier like BERT. Low-complexity routing, classification and retrieval ranking. It's fast, it costs almost nothing per call, and it runs more often than any other node in your system. Almost never put a frontier model here. If you have, your boundaries are wrong.

**Specialist model.** A fine-tuned or domain-specific model that replaces a general-purpose node that's failing on domain work. Contract analysis that depends on specific legal and company language is the classic example. A fine-tuned small model can outperform a frontier model on a narrow domain task, and it's far cheaper.

On fine-tuning versus prompting: start with prompting. If a well-prompted mid-tier model consistently fails on a specific domain task, that's your signal to fine-tune, and not before. Fine-tuning is an optimization, not a starting point.

## Selection traps

These are the things architects skip until something catches fire.

**Hosting constraints.** Can your data leave your tenant? If not, your capability dial is capped at open-weight models on-prem or in a VPC. This isn't a cost optimization. It's a hard constraint that removes half your options before you start.

**Context window.** Is the node stateless, like a classifier that sees 200 tokens, or stateful, like an orchestrator that needs the full conversation history plus retrieved documents plus tool results? A model that excels at short tasks can degrade badly on long ones, and it doesn't degrade gracefully. It hits a cliff. Your orchestrator works perfectly at 8K tokens in testing. In production, conversations hit 30K and suddenly it's ignoring tool results or hallucinating actions. No spec sheet will tell you where that cliff is. You have to find it. The rule: don't test at the median. Test at the 80th percentile or higher.

**Failure mode tolerance.** A generation hallucination is visible and recoverable. A classification failure propagates downstream, silently. Those are completely different risk profiles, and they call for different confidence thresholds, different models and different fallback strategies.

**Silent classification drift.** The scariest failure isn't a hard crash. It's your classifier gradually starting to send 15% of billing questions down the technical support path while nobody notices for weeks. Classification nodes don't just need accuracy checks. They need distribution monitoring. If your routing percentages shift, you have a problem, even if every individual prediction looks fine.

**Modality.** Does the model support all your input types: images, audio, structured documents? Check before you benchmark. Capability doesn't matter if the model can't ingest your data.

## The practical approach

Start from the task, not the model. For each node, answer five questions:

1. **What is the input?** Format, size, modality, sensitivity.
2. **What is the expected output?** Structure, length, accuracy requirements.
3. **What data is allowed to be where?** Hosting, residency, compliance boundaries.
4. **What are the latency requirements?** Real time, near real time, or batch.
5. **What are the cost constraints?** Per-request budget, monthly ceiling, retry tolerance.

After that you should have two or three candidates per node. Not ten, not one. Enough to test, few enough to be rigorous.

### Test with your own data

Don't compare benchmarks. Test with your actual data and your real prompts. For domain-specific use cases, public benchmarks tell you almost nothing.

Build a small golden dataset of representative inputs and outputs per node. Run the candidates against it and score on task-specific metrics: extraction accuracy, classification F1, citation faithfulness. I cover how to build that in [Evaluating Generative AI Systems](/blog/evaluating-generative-ai-systems).

### Cost levers

Prompt caching is supported by the major providers now. If you have a system prompt or a shared context prefix that's the same across calls, caching can cut costs dramatically. At volume, that changes your model selection math.

### Switching cost and lock-in

If you build an orchestration system that's tightly coupled to one model's behavior, switching will be expensive. Three places it bites:

- **Output formats.** Don't parse model output with brittle regex or exact-match JSON keys. A model update subtly changes the formatting and your parser quietly produces garbage.
- **Context handling.** Don't rely on model-specific context window behavior that won't transfer.
- **Tool call syntax.** Don't build around one provider's function calling format.

The fix is to abstract the model interface so your pipeline doesn't know or care which model sits behind each node, and to parse defensively with schema validation. Regulated industries should do this every time, because their model options can change with compliance requirements.

### Fallbacks and versioning

Design a fallback strategy for every node. The trap is a fallback that succeeds but hides quality degradation: the primary fails, a cheaper model returns something technically valid but worse, and no alert fires. Fallbacks need quality thresholds, not just "did it return something."

When you have several models and one fails, you need to be able to trace it. That means structured logging with request IDs that flow through every node, or a tool like LangSmith or Arize.

Pin your model versions explicitly. Don't auto-update. A model update can be a silent breaking change. Treat a version change like a dependency upgrade: it goes through your eval pipeline before it reaches production.

## Start with one model

The biggest antipattern is designing a five-model topology on a whiteboard before you've validated that one well-prompted model can't handle the whole workflow. Start with one. Find where it actually fails. Only then decompose.

Model selection is not a one-time task. It's continuous.

I know that complicates everything I just said. Think of it as job security.
