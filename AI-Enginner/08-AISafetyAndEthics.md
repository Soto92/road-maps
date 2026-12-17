# AI Safety and Ethics

## Overview

AI safety and ethics cover the risks of AI systems and the practices that reduce them. Risks range from biased outputs and privacy leaks to prompt injection, misuse, and unintended actions by agents. Safety is not a one-time review; it is an ongoing engineering and governance practice.

## Understanding Safety Issues

### Bias and Fairness

Models learn from data that reflects historical and social biases. This can produce unfair outcomes in hiring, lending, healthcare, and content moderation.

- **Mitigations:** diverse evaluation data, fairness metrics, human review, and clear escalation paths.
- **Tradeoff:** fairness definitions conflict; optimizing one may worsen another.

### Security and Privacy

AI systems process sensitive data and can leak it through prompts, logs, or outputs.

- **Risks:** data leakage, membership inference, insecure tool access, and over-broad retrieval.
- **Mitigations:** data minimization, redaction, access control, encryption, retention limits, and vendor review.
- **Tradeoff:** stronger privacy controls can reduce personalization and increase friction.

### Prompt Injection Attacks

Untrusted content can contain instructions that hijack the model, especially when the model has tools or access to private data.

- **Direct injection:** a user instructs the model to ignore its rules.
- **Indirect injection:** a retrieved document or web page contains malicious instructions.
- **Mitigations:** treat external content as data, isolate instructions, validate tool calls, use allowlists, and require confirmation for sensitive actions.
- **Tradeoff:** strict isolation reduces capability and can be bypassed by creative inputs.

## Best Practices

### Constrain Inputs and Outputs

- Validate and sanitize inputs.
- Use schemas and allowlists for structured outputs.
- Limit output length and disallow dangerous formats.
- Enforce permissions outside the model.

### Know Your Users and Use Cases

- Define intended use and prohibited use.
- Assess impact on different user groups.
- Provide clear disclosure that users are interacting with AI.
- Offer human support and appeal paths.

### Adversarial Testing

- Red-team prompts, tools, and retrieval sources.
- Test jailbreaks, injection, data exfiltration, and harmful content.
- Include edge cases, multilingual inputs, and encoded payloads.
- Re-test after model or prompt changes.

### Robust Prompt Engineering

- Separate system instructions from user and retrieved content.
- Use delimiters and explicit precedence rules.
- Instruct the model to refuse unsafe requests and say when unsure.
- Avoid relying on prompt wording as the only security control.

### Content Moderation APIs

Use moderation services to detect harmful, abusive, or policy-violating content before or after generation. Combine automated checks with human review for high-impact cases.

### Add End-User IDs to Prompts

Including a stable user or tenant identifier helps with abuse detection, rate limiting, personalization, and audit trails. Handle identifiers carefully to avoid privacy leaks.

## Tradeoffs

| Control | Benefit | Cost |
| --- | --- | --- |
| Strict input filtering | Reduces injection and abuse | False positives and friction |
| Output moderation | Safer responses | Latency and over-blocking |
| Human review | Catches subtle issues | Cost and delay |
| Data minimization | Lower privacy risk | Less context and personalization |
| Tool restrictions | Smaller attack surface | Less capable agents |

## Use Cases

- Customer-facing assistants.
- Agents with access to email, files, or payments.
- Healthcare, finance, and legal applications.
- Content generation and moderation.
- Enterprise search over sensitive documents.

## Best Practices Checklist

- Document intended use, limitations, and known risks.
- Apply least privilege to data and tools.
- Log and monitor safety events.
- Provide user feedback and incident reporting.
- Keep a human in the loop for high-impact decisions.
- Review providers' data usage and retention policies.
- Reassess safety after every model, prompt, or tool change.

## Related Topics

- [AI Agents](07-AIAgents.md)
- [Evaluation and Observability](09-EvaluationAndObservability.md)
- [Context Engineering](03-ContextEngineering.md)
