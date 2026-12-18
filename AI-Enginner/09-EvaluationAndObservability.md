# Evaluation and Observability

## Overview

LLM applications are non-deterministic, data-dependent, and expensive to run. Evaluation tells you whether quality is good enough; observability tells you what is happening in production. Together they close the loop between building, shipping, and improving AI features.

## LLM Observability

### Tracing and Logging

Capture the full request path: prompt, context, model, parameters, tool calls, outputs, latency, and errors. Use correlation IDs to connect multi-step and multi-service flows.

- **Structured logs:** machine-readable events with consistent fields.
- **Traces:** spans for retrieval, model calls, tools, and post-processing.
- **Session replay:** reconstruct conversations for debugging.

### Cost and Latency Monitoring

Track token usage, model cost, time to first token, total latency, and cache hit rates. Break down by feature, user, tenant, and model.

### Production Monitoring

Monitor quality signals, error rates, refusals, safety events, and user feedback. Detect drift when models, prompts, or data change.

### Tools

- **LangSmith:** tracing and evaluation for LLM applications.
- **Langfuse:** open-source observability and evaluation.
- **Helicone:** logging, caching, and cost monitoring.
- **Arize AI:** ML and LLM observability.

## LLM Evaluations

### Evaluation Types

- **Deterministic evals:** exact match, regex, schema validation, unit tests. Fast, cheap, and reproducible.
- **Model-based evals (LLM-as-judge):** a model scores outputs against a rubric. Flexible but needs calibration.
- **Human evals:** experts rate quality, helpfulness, and safety. High signal, high cost.
- **Evaluation metrics:** accuracy, relevance, faithfulness, groundedness, toxicity, latency, and cost.

### Building an Evaluation Set

- Collect representative inputs, including edge cases and failures.
- Define expected behavior and rubrics.
- Version datasets alongside prompts and models.
- Measure retrieval and generation separately for RAG.
- Include adversarial and safety cases.

### Tools

- **DeepEval:** unit-testing framework for LLM outputs.
- **RAGAS:** metrics for retrieval-augmented generation.

## Regression Testing

Regression testing ensures changes do not break existing behavior. For LLM systems:

- Run the evaluation suite on every prompt, model, or pipeline change.
- Compare against a baseline with statistical awareness.
- Gate deployments on quality thresholds.
- Track per-case regressions, not just averages.
- Include latency and cost regressions.

## Tradeoffs

| Choice | Benefit | Cost |
| --- | --- | --- |
| Deterministic evals | Cheap and stable | Limited to checkable properties |
| LLM-as-judge | Scales subjective evaluation | Bias and calibration issues |
| Human review | Highest signal | Slow and expensive |
| Full tracing | Deep debugging | Storage and privacy overhead |
| Strict quality gates | Prevents regressions | Slower releases |

## Use Cases

- Validating a prompt or model change before release.
- Monitoring answer quality and hallucination rates.
- Debugging slow or failing RAG pipelines.
- Tracking cost per feature or tenant.
- Detecting safety and abuse incidents.
- Comparing providers or model versions.

## Best Practices

- Define quality metrics before optimizing.
- Combine automated and human evaluation.
- Sample production traffic for continuous evaluation.
- Log prompts and outputs with privacy safeguards.
- Calibrate LLM judges against human labels.
- Monitor both quality and operational metrics.
- Keep evaluation datasets fresh and representative.

## Common Pitfalls

- Evaluating only happy paths.
- Trusting a single aggregate score.
- Changing prompts without re-running evals.
- Ignoring cost and latency regressions.
- Logging sensitive data without controls.

## Related Topics

- [RAGs](06-RAGs.md)
- [AI Safety and Ethics](08-AISafetyAndEthics.md)
- [AI Models](04-AIModels.md)
