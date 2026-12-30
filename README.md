# Core-RAG-Agentic-Workflow-LangChain-LangGraph-
Goal: By the end of Week 1, you should have a working, self-correcting RAG graph running cleanly in a Python script or notebook before touching any API code.
```mermaid
flowchart TD
    %% Week 1 Styling & Subgraph
    subgraph W1 ["Week 1: Core RAG & Agentic Workflow (LangChain + LangGraph)"]
        direction TB
        D1["<b>Day 1: Setup & Ecosystem</b><br/>Python 3.11+, venv, LangChain/LangGraph,<br/>Vector DB (Chroma/Qdrant), LangSmith"]
        D2["<b>Day 2: Data Ingestion</b><br/>Load PDFs/MD, Recursive Chunking,<br/>Metadata Tagging & Vector Indexing"]
        D3["<b>Day 3: Advanced Retrieval</b><br/>Hybrid Search (Vector + BM25),<br/>Reranking & Basic LCEL Chain"]
        D4["<b>Day 4: Graph State & Nodes</b><br/>TypedDict State, Retrieve, Grade Docs<br/>(Structured Output), Rewrite, Generate"]
        D5["<b>Day 5: Edges & Loops</b><br/>StateGraph Conditional Routing,<br/>Retry Guardrails & Mermaid Diagram"]
        D6["<b>Day 6: Grounding & Memory</b><br/>Hallucination Grader (LLM-as-Judge)<br/>& AsyncSqliteSaver Checkpointer"]
        D7["<b>Day 7: Week 1 Testing</b><br/>10-15 Tricky Queries, LangSmith Trace<br/>Audit & Code Refactoring"]

        D1 --> D2 --> D3 --> D4 --> D5 --> D6 --> D7
    end

    %% Week 2 Styling & Subgraph
    subgraph W2 ["Week 2: Production API, Streaming & Evaluation (FastAPI + Polish)"]
        direction TB
        D8["<b>Day 8: FastAPI Core</b><br/>App Init, Pydantic Schemas,<br/>POST /ingest (UploadFile) & GET /health"]
        D9["<b>Day 9: Chat & Sessions</b><br/>POST /chat (ainvoke + thread_id),<br/>GET /history & Error Handling"]
        D10["<b>Day 10: Real-Time Streaming</b><br/>POST /chat/stream (SSE),<br/>astream Progress & Token Chunks"]
        D11["<b>Day 11: Concurrency & Security</b><br/>Async I/O Audit, Rate Limits, File<br/>Validation & Metadata Filtering"]
        D12["<b>Day 12: Automated Evaluation</b><br/>15-20 Q&A Golden Set, Ragas Metrics<br/>(Relevance, Faithfulness) Comparison"]
        D13["<b>Day 13: Optional Polish</b><br/>Pick One: Minimal UI / Docker<br/>/ Human-in-the-Loop Interrupt"]
        D14["<b>Day 14: Docs & Portfolio</b><br/>README, Architecture Diagram,<br/>Eval Table & Demo Video"]

        D8 --> D9 --> D10 --> D11 --> D12 --> D13 --> D14
    end

    %% Connection between Week 1 and Week 2
    D7 ==>|"Working Agentic RAG Graph"| D8

    %% Styling
    classDef w1node fill:#e3f2fd,stroke:#1565c0,stroke-width:1.5px,color:#0d47a1;
    classDef w2node fill:#e8f5e9,stroke:#2e7d32,stroke-width:1.5px,color:#1b5e20;
    class D1,D2,D3,D4,D5,D6,D7 w1node;
    class D8,D9,D10,D11,D12,D13,D14 w2node;


```mermaid
agentic-rag-app/
├── app/
│   ├── main.py              # FastAPI app entry point & CORS
│   ├── api/
│   │   └── routes.py        # /ingest, /chat, /chat/stream, /history endpoints
│   ├── core/
│   │   └── config.py        # Environment variables & model settings
│   ├── rag/
│   │   ├── ingestion.py     # Document loading, chunking & vector indexing
│   │   └── retriever.py     # Hybrid search & reranking logic
│   └── graph/
│       ├── state.py         # LangGraph TypedDict state schema
│       ├── nodes.py         # Retrieve, Grade, Rewrite, Generate nodes
│       └── workflow.py      # Compiled StateGraph with checkpointer
├── data/                    # Sample PDFs / Markdown files
├── eval/                    # Test Q&A dataset & evaluation scripts
└── requirements.txt
