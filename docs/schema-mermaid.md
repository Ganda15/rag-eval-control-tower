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
