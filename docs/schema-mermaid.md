# Schema Mermaid — RAG Eval Control Tower

```mermaid
flowchart TD
    U[Utilisateur] --> F[Frontend Netlify]
    F --> API[API FastAPI]
    API --> R[Router Agent]
    R -->|Support/ITSM| S[Support Flow]
    R -->|Finance| FIN[Finance Flow]
    S --> HR[Hybrid RAG BM25 + Vector + Reranker]
    FIN --> HR
    HR --> MCP[MCP Tools]
    MCP --> DOC[Documents]
    MCP --> SQL[Text-to-SQL Read-Only]
    MCP --> TICKET[Tickets ITSM]
    MCP --> MARKET[Finance Snapshot]
    HR --> WA[Writer A]
    HR --> WB[Writer B]
    WA --> V[Verifier]
    WB --> V
    V --> JEV[JEV Judge]
    JEV -->|Score faible / desaccord| H[Validation Humaine]
    JEV -->|Score fort| OUT[Reponse sourcee]
    H --> OUT
    API --> DB[(PostgreSQL + pgvector)]
    API --> LF[Langfuse Traces Cout Latence]
    OUT --> EXP[Rapport Export]
```

## A2A + Metrics

```mermaid
flowchart LR
    Router -->|A2A task| Retriever
    Router -->|A2A task| SQLAgent
    Retriever -->|A2A result + citations| Writer
    SQLAgent -->|A2A result + audit| Writer
    Writer -->|A2A draft| Verifier
    Verifier -->|A2A verified| JEV
    JEV -->|PASS/REVISE/ESCALATE| Human
    JEV --> Metrics[Metrics: faithfulness, relevance, Recall@K, hallucination, cost, latency, refusal, disagreement]
    Metrics --> Langfuse
    Metrics --> Alerts[Regression Alerts]
```

## Guardrails

```mermaid
flowchart TD
    Input[Question / Ticket] --> G1[Input Guardrails: PII, injection, finance advice, hors sujet]
    G1 -->|Bloque| Refus[Refus explique + escalade humain]
    G1 -->|OK| Agents[Multi-agents A2A]
    Agents --> G2[Retrieval Guardrails: sources autorisees, citations obligatoires]
    G2 --> G3[SQL Guardrails: SELECT allowlist, LIMIT, injection refusee]
    G3 --> G4[Output Guardrails: phrases non sourcees supprimees, confiance faible refus]
    G4 --> JEV[JEV Judge]
    JEV -->|PASS| Answer[Reponse]
    JEV -->|REVISE/ESCALATE| Human[Validation humaine]
```

## RGPD

```mermaid
flowchart TD
    Data[Donnees utilisateur] --> Consent[Consentement / base legale]
    Consent --> Minimisation[Minimisation: seulement necessaire]
    Minimisation --> PII[Detection et masquage PII]
    PII --> EU[Hebergement UE / sous-traitants listes]
    EU --> Access[Acces role-based + audit log]
    Access --> Retention[Duree conservation + suppression]
    Retention --> Rights[Droits: acces, rectification, effacement, export]
    Rights --> DPA[Registre traitements + DPA]
    PII --> NoTrain[Pas entrainement sur donnees client sans accord]
```

## Mes 21 competences RNCP37827 — autre facon

Certification Developpeur IA obtenue decembre 2026, 21/21 competences validees.

```mermaid
mindmap
  root((21 competences))
    Data
      Collecte donnees
      Nettoyage donnees
      SQL PostgreSQL
      Pipelines data
      Big data Parquet PySpark
    IA
      Machine learning
      Deep learning bases
      LLM prompts
      RAG embeddings
      Agents LangGraph
      MCP A2A
    Produit
      API FastAPI
      Frontend integration
      Docker deploiement
      Git GitHub Actions
      Tests evaluation
      Observabilite Langfuse
    Confiance
      Guardrails
      RGPD securite
      Documentation
      Presentation metier
```
