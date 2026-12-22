<img src="./banner-v2.svg" width="100%" alt="Sai Vilok Reddy: AI, backend and data">

Computer Science (AI) undergraduate at Amrita, Bengaluru, class of 2027. I like problems that need persistent research.

**Open to opportunities** · [LinkedIn](https://linkedin.com/in/sai-vilok-reddy) · [Email](mailto:gvilokreddy@gmail.com)

---

## Case 01 · Can you trust an LLM's answer?
**MSSES, an LLM reliability evaluator** · team project

It rephrases the question, attacks it, checks the claims and traces the reasoning.

> **My part:** one of my two main projects. I dug into how an LLM can best be evaluated, and that research was the hard part.

```mermaid
flowchart LR
  P([Prompt]) --> S[Semantic stability]
  P --> A[Adversarial attacks]
  P --> R[Reasoning stability]
  P --> H[Hallucination checks]
  R --> K[Reasoning trajectory]
  S & A & R & H & K --> G{{Reliability score and risk class}}
  classDef lead fill:#312e81,stroke:#a78bfa,color:#fff
  class P,G lead
```

| Finding (Llama 3.3 70B, one prompt, 3 runs) | Score |
|---|---|
| Hallucination module (strongest) | 92.36% |
| Adversarial attack module (weakest) | 50.88% |
| Overall reliability | 78.41% |

`Python` `Flask` `REST API` `SQLite` `JavaScript`

## Case 02 · Does every document need a heavy model?
**Adaptive NLP Anonymization Platform**

Routes each document to a light or heavy pipeline to mask personal data.

> **My part:** one of my two main projects. It's where I learned to work with Docker and Kubernetes in the cloud.

`Python` `Streamlit` `Docker` `Kubernetes` `MinIO`

<details><summary>How it works</summary>

```mermaid
flowchart LR
  U[Document] --> C{Complexity router}
  C -->|simple| L[spaCy + regex]
  C -->|complex| B[BERT-Large + regex]
  L & B --> O[Anonymized file]
  O --> M[(MinIO storage)]
  L & B --> D[(SQLite logs)]
  classDef lead fill:#134e4a,stroke:#2dd4bf,color:#fff
  class C lead
```

</details>

## Case 03 · Which wallets are behaving strangely?
**ChainGuard, blockchain transaction analysis** · team project

Profiled 2.84M+ Bitcoin addresses and flagged the most unusual 1% for review.

`PySpark` `GraphX` `Spring Boot` `React`

<details><summary>How it works</summary>

```mermaid
flowchart LR
  T[(Transactions)] --> F[Spark features] --> I[Isolation Forest] --> W{{Flagged wallets}}
  T --> X[GraphX analysis]
  W & X --> D[API and dashboard]
  classDef lead fill:#4c0519,stroke:#fb7185,color:#fff
  class W lead
```

</details>

---

## Also in the notebook
- **Understand well:** how LLMs work, RAG, attention networks, agentic AI
- **Earlier work:** classification on speech and text, and drug response prediction from medical data
- **Computer vision:** YOLO object detection models

---

![Skills](https://skillicons.dev/icons?i=python,java,js,c,flask,spring,mysql,mongodb,docker,kubernetes,linux,git,aws)

<sub>AWS Academy Cloud Foundations · Google Cloud Cybersecurity Certificate</sub>
