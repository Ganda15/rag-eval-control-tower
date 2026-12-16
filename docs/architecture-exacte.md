# Architecture exacte — RAG Eval Control Tower

Utilisateur -> Frontend Netlify -> API FastAPI -> Orchestrateur LangGraph

Agents: Router support/ITSM ou finance; Retriever Hybrid RAG BM25 + vectoriel + reranker; SQL Agent Text-to-SQL read-only; MCP Tools documents/tickets/finance/observabilite; Writer A/B; Verifier phrases non sourcees; JEV Judge fidelite/pertinence/securite; Guardrails refus/escalade; Human Validation approuver/corriger/rejeter.

Donnees: PostgreSQL utilisateurs/documents/questions/runs/validations; pgvector/Chroma embeddings; fichiers support/finance; Langfuse traces/tokens/cout/latence/scores JEV.

Sortie: reponse sourcee + citations + score qualite + cout/latence + traces + rapport export.
Securite: secrets serveur, SQL SELECT allowlist + LIMIT, audit log, aucune donnee personnelle demo, finance public information seulement.
