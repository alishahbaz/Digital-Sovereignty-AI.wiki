# Digital Sovereignty & AI

**Digital sovereignty** is the ability to keep control over your digital systems: data, operations, technology, and AI.

A single AI interaction can move across many systems and jurisdictions: data in one country, computation in another, a model developed elsewhere, and actions triggered in a fourth location. The central question is simple: **Who is in control?**

## The 4-layer model

| Layer | Plain English | Core question |
|---|---|---|
| **Data** | You control your information | Where is it stored, who can access it, and what rules apply? |
| **Operations** | You control where work runs | Where is the workload deployed, who manages it, and how is it monitored? |
| **Technology** | You control the stack and options | Can I switch components without major disruption? |
| **AI** | You control the intelligence | Which models are used, where do they run, and who is accountable? |

## How to read this wiki

Start with [Concepts](Concepts), then review each layer:

- [Data Sovereignty](Data-Sovereignty)
- [Operational Sovereignty](Operational-Sovereignty)
- [Technology Sovereignty](Technology-Sovereignty)
- [AI Sovereignty](AI-Sovereignty)

Use [Key Questions](Key-Questions) as a checklist and [Diagrams](Diagrams) to visualize the system.

## One interaction, many control points

```mermaid
flowchart LR
    You["You / Your Data"] --> App["Application"]
    App --> Compute["Processing / Compute"]
    Compute --> Model["AI Model / Agent"]
    Model --> Output["Report / Action"]
    Output --> You
```

At each arrow, ask: **Who is in control?**

## Bottom line

Digital sovereignty is not about blocking AI. It is about making AI trustworthy, inspectable, and under your control.
