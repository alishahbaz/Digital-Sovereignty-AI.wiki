# Diagrams

This page contains the main diagrams for the wiki.

The diagrams use **Mermaid**. GitHub renders Mermaid in many Markdown contexts. If your wiki does not render them, export them as images or use the ASCII fallbacks.

## 1. One AI interaction across many systems

```mermaid
flowchart LR
    You["You / Your Data"] --> App["Application"]
    App --> Compute["Processing / Compute"]
    Compute --> Model["AI Model / Agent"]
    Model --> Output["Report / Action"]
    Output --> You
```

**ASCII fallback**

```
You/Data -> Application -> Processing/Compute -> AI Model/Agent -> Output/Action -> You
```

**Control questions**

- Where is the data?
- Where does the work run?
- Which technology is used?
- Which model is used?
- Who is accountable?

## 2. Digital sovereignty layers

```mermaid
flowchart TB
    DS["Digital Sovereignty"] --> Data["Data"]
    DS --> Ops["Operations"]
    DS --> Tech["Technology"]
    DS --> AI["AI / Intelligence"]
```

**ASCII fallback**

```
Digital Sovereignty
├── Data
├── Operations
├── Technology
└── AI / Intelligence
```

## 3. Data sovereignty

```mermaid
flowchart LR
    Sources["Data sources"] --> Rest["At rest"]
    Rest --> Use["In use"]
    Use --> Motion["In motion"]
    Motion --> Return["Returned / used"]
```

**ASCII fallback**

```
Data sources -> At rest -> In use -> In motion -> Returned/used
```

## 4. Operational sovereignty

```mermaid
flowchart TB
    Request["Request from user/system"] --> App["App runtime"]
    App --> Infra["Cloud region / data center"]
    Infra --> Compute["Compute / GPU / storage"]
    Infra --> Network["Networking / API"]
    Compute --> Model["Model call"]
    Model --> Response["Response / action"]
    Infra --> Ops["Ops controls: access, monitoring, failover"]
```

**ASCII fallback**

```
Request -> App -> Cloud region/data center
                 ├── Compute/GPU/storage -> Model call -> Response/action
                 ├── Networking/API
                 └── Ops controls
```

## 5. Technology sovereignty

```mermaid
flowchart TB
    App["AI application"] --> Model["Model provider"]
    App --> Vector["Vector store"]
    App --> API["API"]
    App --> Framework["AI framework"]
    App --> Agent["Agent platform"]
    App --> Third["Other services"]
    Model --> Switch["Can I switch?"]
    Vector --> Switch
    API --> Switch
```

**ASCII fallback**

```
AI application
├── Model provider
├── Vector store
├── API
├── AI framework
├── Agent platform
└── Other services
```

## 6. AI sovereignty

```mermaid
flowchart TB
    Input["Data + task"] --> Model["Model selection"]
    Model --> Inference["Inference / processing"]
    Inference --> Reason["Retrieval / reasoning"]
    Reason --> Tools["Tools / actions"]
    Tools --> Output["Output / decision"]
    Inference --> Audit["Audit trail"]
    Tools --> Account["Accountability"]
```

**ASCII fallback**

```
Data + task -> Model selection -> Inference -> Retrieval/reasoning -> Tools/actions -> Output/decision
                     ├── Audit trail
                     └── Accountability
```

## How to use these diagrams

- Use diagram 1 in presentations.
- Use diagram 2 for onboarding.
- Use diagrams 3-6 for architecture reviews.
- Use the ASCII fallbacks in plain Markdown environments.

## Related

- [Home](Home)
- [Key Questions](Key-Questions)
