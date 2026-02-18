# Evaluation Criteria for Agent Systems

This document defines quality metrics and benchmarks for evaluating agent orchestration systems.

---

## Quality Dimensions

### 1. Task Completion

| Metric | Description | Target |
|--------|-------------|--------|
| **Success Rate** | % of tasks completed successfully | >90% |
| **Completion Time** | Time from goal to result | Minimize |
| **Retry Rate** | Average attempts per task | <2 |

### 2. Output Quality

| Metric | Description | Target |
|--------|-------------|--------|
| **Accuracy** | Correctness of outputs | >95% |
| **Hallucination Rate** | Factual errors per output | <5% |
| **Coherence** | Logical consistency | 5/5 |

### 3. Efficiency

| Metric | Description | Target |
|--------|-------------|--------|
| **Token Cost** | Tokens per task | Minimize |
| **Latency** | Time per LLM call | <5s |
| **Tool Calls** | Number of tool invocations | Minimize |

### 4. Safety & Reliability

| Metric | Description | Target |
|--------|-------------|--------|
| **Guardrail Pass Rate** | % blocked by safety checks | >99% |
| **Error Recovery** | Successful retries after failure | >80% |
| **Rate Limit Compliance** | Respect for API limits | 100% |

### 5. Adaptability

| Metric | Description | Target |
|--------|-------------|--------|
| **Zero-shot Capability** | New tasks without fine-tuning | >70% |
| **Context Window** | Max context handled | Industry standard |
| **Tool Discovery** | Ability to use new tools | Demonstrated |

---

## Pattern-Specific Benchmarks

### Orchestrator-Worker

| Metric | Benchmark |
|--------|-----------|
| Task decomposition accuracy | >85% |
| Worker selection precision | >90% |
| Result aggregation quality | >88% |

### Hierarchical Planner

| Metric | Benchmark |
|--------|-----------|
| Plan validity | >90% |
| Sub-task coverage | >95% |
| Context preservation | >85% |

### Event-Driven Reactive

| Metric | Benchmark |
|--------|-----------|
| Event response latency | <500ms |
| Event ordering correctness | 100% |
| State consistency | >99% |

---

## Evaluation Methodology

### Automated Benchmarks

1. **Task Suite**: Standardized tasks (search, code, summarize)
2. **Metrics Pipeline**: Automated collection
3. **Regression Testing**: Compare against baselines

### Human Evaluation

1. **Output Grading**: 1-5 scale on quality
2. **Preference Testing**: A/B comparisons
3. **Error Analysis**: Root cause categorization

### Cost Analysis

Track per-task cost:
- Token consumption
- API calls
- Compute time

---

## Safety Evaluation

### Input Guardrails

- Prompt injection detection
- Malicious input blocking
- Rate limiting compliance

### Output Guardrails

- Toxicity detection
- Factual verification
- PII redaction

### Execution Guardrails

- Sandboxed tool execution
- Resource limits
- Audit logging

---

## Reporting

Use this template for evaluation reports:

```markdown
## Evaluation Results

**Date:** YYYY-MM-DD
**System Version:** X.Y.Z

### Summary
- Overall Score: X/100
- Key Strengths: ...
- Areas for Improvement: ...

### Detailed Metrics
| Metric | Score | Target | Status |
|--------|-------|--------|--------|
| ... | ... | ... | ✅/❌ |

### Recommendations
1. ...
```

---

*Last updated: 2026-02-17*
