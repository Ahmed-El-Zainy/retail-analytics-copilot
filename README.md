# retail-analytics-copilot
```

retail-analytics-copilot/
├─ agent/
│ ├─ graph_hybrid.py │ ├─ dspy_signatures.py # your LangGraph (≥6 nodes + repair loop)
# DSPy Signatures/Modules
(Router/NL→SQL/Synth)
│ ├─ rag/retrieval.py # TF-IDF or simple retriever (chunking +
search)
│ └─ tools/sqlite_tool.py # DB access + schema introspection
├─ data/
│ └─ northwind.sqlite # downloaded DB
├─ docs/
│ ├─ marketing_calendar.md
│ ├─ kpi_definitions.md
│ ├─ catalog.md
│ └─ product_policy.md
├─ sample_questions_hybrid_eval.jsonl
├─ run_agent_hybrid.py # main entrypoint (CLI contract below)
└─ requirements.txt
```

