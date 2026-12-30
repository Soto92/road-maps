# Data Fluency

## Overview

Data fluency is the ability to ask questions, query data, interpret results, and make decisions with evidence. PMs do not need to be data scientists, but they need enough skill to validate assumptions and challenge conclusions.

## SQL Basics

SQL is the standard language for querying relational data.

### Core Concepts

- **SELECT / FROM / WHERE:** choose columns and filter rows.
- **JOIN:** combine tables on related keys.
- **GROUP BY / HAVING:** aggregate and filter groups.
- **ORDER BY / LIMIT:** sort and bound results.
- **CTEs (`WITH`):** break complex queries into readable steps.
- **Window functions:** rank, lag, and aggregate without collapsing rows.

### PM Use Cases

- Count users by segment.
- Measure conversion and retention.
- Investigate a metric change.
- Validate an experiment.
- Build a cohort or funnel query.

**Tradeoffs:** SQL is powerful and transparent but requires schema knowledge and careful handling of joins and nulls.

## Analyzing Data with AI

AI tools can speed up analysis.

- Generate SQL from natural language (verify before running).
- Summarize datasets and identify patterns.
- Explain unfamiliar schemas.
- Draft charts and narratives.
- Cluster qualitative feedback.

**Cautions:** validate outputs, check assumptions, and never paste sensitive data into unapproved tools.

## A/B Testing

Compare variants to measure the impact of changes.

### Process

1. Define a hypothesis and primary metric.
2. Choose a random assignment unit.
3. Calculate sample size and duration.
4. Run the test without peeking.
5. Analyze effect size and significance.
6. Check guardrail metrics.
7. Decide and document.

**Tradeoffs:** strong causal evidence but requires traffic, discipline, and careful design; not suitable for rare or long-term effects.

## Cohort Analysis

Group users by shared traits or start dates to study behavior over time.

- **Acquisition cohorts:** by signup month.
- **Behavioral cohorts:** by first action or feature use.
- **Retention curves:** compare how groups decay.
- **Revenue cohorts:** track expansion and churn.

**Tradeoffs:** reveals trends hidden by aggregates but requires enough data and consistent definitions.

## Tradeoffs

| Method | Strength | Limitation |
| --- | --- | --- |
| SQL | Flexible, transparent | Schema and query complexity |
| AI analysis | Fast exploration | Accuracy and privacy risk |
| A/B testing | Causal evidence | Traffic and time requirements |
| Cohort analysis | Longitudinal insight | Data volume and definition drift |

## Use Cases

- Diagnosing a drop in conversion or retention.
- Validating a feature's impact.
- Segmenting users for targeting.
- Building a metrics dashboard.
- Preparing a business review.

## Best Practices

- Start with a clear question and metric definition.
- Inspect data quality before analyzing.
- Distinguish correlation from causation.
- Use control groups where possible.
- Document queries and assumptions.
- Visualize distributions, not just averages.

## Common Pitfalls

- Cherry-picking favorable time windows.
- Ignoring survivorship bias.
- Peeking at experiments and stopping early.
- Confusing statistical significance with practical significance.
- Trusting AI-generated queries without review.

## Related Topics

- [Goals and Metrics](11-GoalsAndMetrics.md)
- [Validation](07-Validation.md)
- [Designing AI Features](20-DesigningAIFeatures.md)
