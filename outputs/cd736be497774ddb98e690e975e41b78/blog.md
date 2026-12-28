# Building a Production-Ready RAG System with PostgreSQL and LangGraph

## Architecting Production RAG: PostgreSQL + LangGraph Overview

Traditional RAG systems typically execute a rigid, linear pipeline: ingest a query, embed it, retrieve chunks, and pass them to an LLM for generation. While straightforward, these linear chains fail silently when retrieval returns noisy data or hallucinated answers. Agentic state graphs solve this by introducing conditional edges and self-correcting loops, allowing the system to grade retrieved context, rewrite queries, or fallback to alternative retrieval strategies dynamically.

Powering this architecture requires a robust persistence layer. PostgreSQL manages relational metadata alongside raw content through a clean schema split. A `documents` table stores source-level metadata and ingestion status, while a child `chunks` table holds text segments, vector embeddings, and full-text search vectors linked by a foreign key. 

> **[IMAGE GENERATION FAILED]** PostgreSQL acts as the single source of truth, combining vector embeddings and full-text search indices inside a unified schema.
>
> **Alt:** Architecture diagram of hybrid RAG using PostgreSQL and pgvector
>
> **Prompt:** Technical architecture diagram illustrating a RAG system. PostgreSQL database containing vector embeddings and full-text search tables connected to a LangGraph orchestration layer. Clean minimalist vector graphic with labeled blocks.
>
> **Error:** 429 RESOURCE_EXHAUSTED. {'error': {'code': 429, 'message': 'You exceeded your current quota, please check your plan and billing details. For more information on this error, head to: https://aistudio.google.com/docs/rate-limits. To monitor your current usage, head to: https://aistudio.google.com/rate-limit. \n* Quota exceeded for metric: generativelanguage.googleapis.com/generate_content_free_tier_requests, limit: 0, model: gemini-2.5-flash-preview-image, description: Generate content requests per day limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.\n* Quota exceeded for metric: generativelanguage.googleapis.com/generate_content_free_tier_requests, limit: 0, model: gemini-2.5-flash-preview-image, description: Generate content requests per minute limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.\n* Quota exceeded for metric: generativelanguage.googleapis.com/generate_content_free_tier_input_token_count, limit: 0, model: gemini-2.5-flash-preview-image, description: Generate content input tokens per minute limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.\nPlease retry in 23h42m12.632142184s.', 'status': 'RESOURCE_EXHAUSTED', 'details': [{'@type': 'type.googleapis.com/google.rpc.Help', 'links': [{'description': 'Learn more about Gemini API quotas', 'url': 'https://aistudio.google.com/docs/rate-limits'}]}, {'@type': 'type.googleapis.com/google.rpc.QuotaFailure', 'violations': [{'description': 'Generate content requests per day limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.', 'quotaMetric': 'generativelanguage.googleapis.com/generate_content_free_tier_requests', 'quotaId': 'GenerateRequestsPerDayPerProjectPerModel-FreeTier', 'quotaDimensions': {'model': 'gemini-2.5-flash-preview-image', 'location': 'global'}}, {'description': 'Generate content requests per minute limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.', 'quotaMetric': 'generativelanguage.googleapis.com/generate_content_free_tier_requests', 'quotaId': 'GenerateRequestsPerMinutePerProjectPerModel-FreeTier', 'quotaDimensions': {'model': 'gemini-2.5-flash-preview-image', 'location': 'global'}}, {'description': 'Generate content input tokens per minute limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.', 'quotaMetric': 'generativelanguage.googleapis.com/generate_content_free_tier_input_token_count', 'quotaId': 'GenerateContentInputTokensPerModelPerMinute-FreeTier', 'quotaDimensions': {'location': 'global', 'model': 'gemini-2.5-flash-preview-image'}}]}, {'@type': 'type.googleapis.com/google.rpc.RetryInfo', 'retryDelay': '85332s'}]}}


Leveraging `pgvector` alongside native PostgreSQL text search enables high-performance hybrid retrieval within a single database instance. You can combine dense vector similarity searches (using HNSW or IVFFlat indexing) with traditional BM25-style full-text search (`tsvector`), merging and reranking results before they ever hit your orchestration layer. This eliminates the operational overhead of maintaining a separate dedicated vector database.

To orchestrate these hybrid retrieval and generation steps, LangGraph relies on a strongly typed state dictionary. This core state schema acts as the single source of truth passed between nodes, typically tracking:

* The initial user query and rewritten query variants.
* The retrieved document chunks and their associated relevance scores.
* Generation history, error flags, and loop counters to prevent infinite agentic recursion.

## Setting Up PostgreSQL and pgvector for Scalable Storage

To build a production-grade RAG pipeline, your storage layer must efficiently handle both dense vector embeddings and sparse keyword lookups. We begin by initializing the pgvector extension and creating structured tables with explicit dimension sizes matching your embedding model.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    metadata JSONB,
    embedding VECTOR(1536),
    tsv TSVECTOR GENERATED ALWAYS AS (to_tsvector('english', content)) STORED
);

CREATE INDEX documents_tsv_idx ON documents USING gin(tsv);
```

When scaling data ingestion, choosing the right index is critical ([pgvector Deep Dive — HNSW, IVFFlat, and Tuning Postgres for Vector Search](https://blog.rajpoot.dev/posts/postgresql/pgvector-deep-dive-hnsw-tuning)). Hierarchical Navigable Small World (HNSW) graphs offer superior query recall and faster search speeds at the cost of higher memory consumption and slower index build times. Conversely, Inverted File with Flat Quantization (IVFFlat) provides fast ingestion speeds and low memory overhead, but requires careful tuning of the `lists` parameter and suffers from lower recall during dynamic updates ([pgvector Deep Dive — HNSW, IVFFlat, and Tuning Postgres for Vector Search](https://blog.rajpoot.dev/posts/postgresql/pgvector-deep-dive-hnsw-tuning)). For high-throughput production workloads, HNSW is generally preferred despite its build-time penalty.

Building these vector indexes over millions of rows requires adjusting Postgres memory parameters to prevent disk-writing bottlenecks. Before executing the index creation statement, temporarily ramp up your session memory ([How to scale vector search in Postgres (pgvector) for RAG and AI agents: memory limits, filtering, and when to go hybrid](https://clickhouse.com/resources/engineering/scale-vector-search-postgres)):

```sql
SET maintenance_work_mem = '4GB';
SET max_parallel_maintenance_workers = 4;

CREATE INDEX documents_hnsw_idx ON documents 
USING hnsw (embedding vector_cosine_ops) 
WITH (m = 16, ef_construction = 64);
```

Finally, pure vector search can miss exact keyword matches. We implement a hybrid retrieval function that combines cosine distance vector search with Postgres full-text search (BM25-style ranking via `ts_rank_cd`), merging results using Reciprocal Rank Fusion (RRF) directly inside SQL ([Production RAG with LangChain & LangGraph: Retrieval, Reranking & Agentic Workflows - DEV Community](https://dev.to/ipsphil_digital/production-rag-with-langchain-langgraph-retrieval-reranking-agentic-workflows-1kd9)).

```sql
CREATE OR REPLACE FUNCTION hybrid_search(
    query_text TEXT,
    query_embedding VECTOR(1536),
    match_count INT
)
RETURNS TABLE (id INT, content TEXT, combined_score FLOAT) AS $$
BEGIN
    RETURN QUERY
    WITH vector_matches AS (
        SELECT id, content, 
               1 - (embedding <=> query_embedding) AS v_score,
               ROW_NUMBER() OVER (ORDER BY embedding <=> query_embedding) as v_rank
        FROM documents
        ORDER BY embedding <=> query_embedding
        LIMIT match_count * 2
    ),
    fts_matches AS (
        SELECT id, content,
               ts_rank_cd(tsv, plainto_tsquery('english', query_text)) AS f_score,
               ROW_NUMBER() OVER (ORDER BY ts_rank_cd(tsv, plainto_tsquery('english', query_text)) DESC) as f_rank
        FROM documents
        WHERE tsv @@ plainto_tsquery('english', query_text)
        ORDER BY f_score DESC
        LIMIT match_count * 2
    )
    SELECT 
        COALESCE(v.id, f.id) AS id,
        COALESCE(v.content, f.content) AS content,
        (COALESCE(1.0 / (60 + v.v_rank), 0.0) + COALESCE(1.0 / (60 + f.f_rank), 0.0))::FLOAT AS combined_score
    FROM vector_matches v
    FULL OUTER JOIN fts_matches f ON v.id = f.id
    ORDER BY combined_score DESC
    LIMIT match_count;
END;
$$ LANGUAGE plpgsql;
```

## Defining State Schemas and State Management in LangGraph

Robust state management is foundational for production-grade retrieval-augmented generation systems ([Source](https://www.c-sharpcorner.com/article/building-ai-workflows-with-langgraph-state-management-and-multi-agent-orchestra)). LangGraph maintains data flow across multi-node pipelines using explicit graph schemas that pass execution state between retrieval, grading, and generation nodes ([Source](https://docs.langchain.com/oss/python/langgraph/agentic-rag)).

> **[IMAGE GENERATION FAILED]** TypedDict state flow showing how custom reducers safely append document chunks across iterative node transitions.
>
> **Alt:** LangGraph state dictionary schema and reducer flow
>
> **Prompt:** Software architecture diagram showing a LangGraph state dictionary with annotated keys and operator.add reducer logic. Clean technical diagram, developer focused, dark text on light background.
>
> **Error:** 429 RESOURCE_EXHAUSTED. {'error': {'code': 429, 'message': 'You exceeded your current quota, please check your plan and billing details. For more information on this error, head to: https://aistudio.google.com/docs/rate-limits. To monitor your current usage, head to: https://aistudio.google.com/rate-limit. \n* Quota exceeded for metric: generativelanguage.googleapis.com/generate_content_free_tier_input_token_count, limit: 0, model: gemini-2.5-flash-preview-image, description: Generate content input tokens per minute limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.\n* Quota exceeded for metric: generativelanguage.googleapis.com/generate_content_free_tier_requests, limit: 0, model: gemini-2.5-flash-preview-image, description: Generate content requests per minute limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.\n* Quota exceeded for metric: generativelanguage.googleapis.com/generate_content_free_tier_requests, limit: 0, model: gemini-2.5-flash-preview-image, description: Generate content requests per day limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.\nPlease retry in 23h42m12.406450993s.', 'status': 'RESOURCE_EXHAUSTED', 'details': [{'@type': 'type.googleapis.com/google.rpc.Help', 'links': [{'description': 'Learn more about Gemini API quotas', 'url': 'https://aistudio.google.com/docs/rate-limits'}]}, {'@type': 'type.googleapis.com/google.rpc.QuotaFailure', 'violations': [{'description': 'Generate content input tokens per minute limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.', 'quotaMetric': 'generativelanguage.googleapis.com/generate_content_free_tier_input_token_count', 'quotaId': 'GenerateContentInputTokensPerModelPerMinute-FreeTier', 'quotaDimensions': {'location': 'global', 'model': 'gemini-2.5-flash-preview-image'}}, {'description': 'Generate content requests per minute limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.', 'quotaMetric': 'generativelanguage.googleapis.com/generate_content_free_tier_requests', 'quotaId': 'GenerateRequestsPerMinutePerProjectPerModel-FreeTier', 'quotaDimensions': {'location': 'global', 'model': 'gemini-2.5-flash-preview-image'}}, {'description': 'Generate content requests per day limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.', 'quotaMetric': 'generativelanguage.googleapis.com/generate_content_free_tier_requests', 'quotaId': 'GenerateRequestsPerDayPerProjectPerModel-FreeTier', 'quotaDimensions': {'location': 'global', 'model': 'gemini-2.5-flash-preview-image'}}]}, {'@type': 'type.googleapis.com/google.rpc.RetryInfo', 'retryDelay': '85332s'}]}}


We begin by defining TypedDict graph states incorporating user queries, retrieved documents, generation outputs, and loop counters ([Source](https://docs.langchain.com/oss/python/langgraph/agentic-rag)). Using Python's `Annotated` type allows us to map custom reducer functions directly to state keys.

```python
from typing import List, TypedDict, Annotated
import operator

class RAGState(TypedDict):
    question: str
    documents: Annotated[List[str], operator.add]
    generation: str
    loop_step: int
```

Configuring custom reducers allows you to safely append or merge historical conversation and agent state updates ([Source](https://medium.com/@bharatraj1918/langgraph-state-management-part-1-how-langgraph-manages-state-for-multi-agent-workflows-da64d352c43b)). Instead of overwriting previous document lists during iterative retrieval steps, the `operator.add` reducer concatenates new chunks with existing context.

To integrate checkpointing mechanisms and persist execution state across node transitions ([Source](https://docs.langchain.com/oss/python/langgraph/agentic-rag)), attach a checkpointer such as `MemorySaver` or a Postgres-backed saver during compilation:

```python
from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import StateGraph

workflow = StateGraph(RAGState)
# Add nodes and edges here...
memory = MemorySaver()
app = workflow.compile(checkpointer=memory)
```

Finally, handle edge cases where state values exceed context windows or corrupt graph memory ([Source](https://docs.leanware.co/insights/langgraph-rag-agentic)). Implement guardrails inside your grading and rewriting nodes to truncate historical arrays, drop low-relevance documents, and reset `loop_step` counters before memory bloat triggers token limits or context overflow errors.

## Building the Retrieval and Reranking Nodes

With your PostgreSQL schema and hybrid search functions in place, the next step is implementing the asynchronous retrieval and processing nodes within your LangGraph workflow. These nodes handle database querying, document relevance filtering, cross-encoder reranking, and telemetry logging to maintain strict system performance.

First, write the retrieval node to query the PostgreSQL hybrid search function with user inputs asynchronously. This ensures your event loop remains unblocked during high concurrent traffic.

```python
import asyncio
import time
import asyncpg
from typing import Dict, Any

async def retrieve_node(state: Dict[str, Any]) -> Dict[str, Any]:
    query = state["question"]
    start_time = time.perf_counter()
    
    # Execute hybrid search against PostgreSQL pgvector function
    conn = await asyncpg.connect(state["db_dsn"])
    try:
        rows = await conn.fetch(
            "SELECT * FROM hybrid_search($1, $2, $3)", 
            query, state["embedding"], 5
        )
        documents = [row["content"] for row in rows]
    finally:
        await conn.close()
        
    duration = time.perf_counter() - start_time
    print(f"[Telemetry] Retrieval latency: {duration:.4f}s")
    
    return {"documents": documents, "retrieval_latency": duration}
```

Next, implement a document grading node to evaluate relevance and filter out hallucination-prone noise. This node invokes a lightweight evaluator model to drop low-scoring text chunks before they reach the generation context window.

Following grading, incorporate an external cross-encoder reranker to re-score documents before context assembly. Cross-encoders examine the query and candidate document jointly, drastically improving precision compared to bi-encoder vector distances alone. 

Finally, measure and log retrieval latency to detect bottlenecks in database execution plans. Tracking these execution timings inside your nodes lets you instantly flag index scan regressions or poorly tuned `work_mem` allocations in PostgreSQL.

## Orchestrating Conditional Edges and Self-Correction Loops

Static retrieval pipelines frequently fail when queries are ambiguous or vector search yields irrelevant passages. To resolve this, LangGraph allows you to construct dynamic feedback loops that evaluate retrieved content and refine inputs iteratively before final generation. 

> **[IMAGE GENERATION FAILED]** Agentic feedback loop evaluating document relevance, triggering query rewriting or response generation based on conditional edge logic.
>
> **Alt:** LangGraph conditional routing and self-correction feedback loop
>
> **Prompt:** Flowchart diagram of an AI agent loop: Retrieve node passes docs to Grader node, conditional edge checks relevance, loops back to Rewrite Query if low score, otherwise proceeds to Generate Response. Clear flowchart.
>
> **Error:** 429 RESOURCE_EXHAUSTED. {'error': {'code': 429, 'message': 'You exceeded your current quota, please check your plan and billing details. For more information on this error, head to: https://aistudio.google.com/docs/rate-limits. To monitor your current usage, head to: https://aistudio.google.com/rate-limit. \n* Quota exceeded for metric: generativelanguage.googleapis.com/generate_content_free_tier_input_token_count, limit: 0, model: gemini-2.5-flash-preview-image, description: Generate content input tokens per minute limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.\n* Quota exceeded for metric: generativelanguage.googleapis.com/generate_content_free_tier_requests, limit: 0, model: gemini-2.5-flash-preview-image, description: Generate content requests per minute limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.\n* Quota exceeded for metric: generativelanguage.googleapis.com/generate_content_free_tier_requests, limit: 0, model: gemini-2.5-flash-preview-image, description: Generate content requests per day limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.\nPlease retry in 23h42m12.147420965s.', 'status': 'RESOURCE_EXHAUSTED', 'details': [{'@type': 'type.googleapis.com/google.rpc.Help', 'links': [{'description': 'Learn more about Gemini API quotas', 'url': 'https://aistudio.google.com/docs/rate-limits'}]}, {'@type': 'type.googleapis.com/google.rpc.QuotaFailure', 'violations': [{'description': 'Generate content input tokens per minute limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.', 'quotaMetric': 'generativelanguage.googleapis.com/generate_content_free_tier_input_token_count', 'quotaId': 'GenerateContentInputTokensPerModelPerMinute-FreeTier', 'quotaDimensions': {'model': 'gemini-2.5-flash-preview-image', 'location': 'global'}}, {'description': 'Generate content requests per minute limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.', 'quotaMetric': 'generativelanguage.googleapis.com/generate_content_free_tier_requests', 'quotaId': 'GenerateRequestsPerMinutePerProjectPerModel-FreeTier', 'quotaDimensions': {'model': 'gemini-2.5-flash-preview-image', 'location': 'global'}}, {'description': 'Generate content requests per day limit exceeded on Free Tier. See https://aistudio.google.com/docs/rate-limits.', 'quotaMetric': 'generativelanguage.googleapis.com/generate_content_free_tier_requests', 'quotaId': 'GenerateRequestsPerDayPerProjectPerModel-FreeTier', 'quotaDimensions': {'location': 'global', 'model': 'gemini-2.5-flash-preview-image'}}]}, {'@type': 'type.googleapis.com/google.rpc.RetryInfo', 'retryDelay': '85332s'}]}}


To implement this workflow, begin by defining conditional edge functions that inspect the document grader's output stored in the graph state. These functions evaluate boolean metrics or relevance scores produced by a lightweight grading step:

```python
def check_document_relevance(state: AgentState) -> str:
    """Inspects grader output to decide next execution step."""
    if not state.get("documents"):
        return "rewrite_query"
    
    # Check proportion of documents passing the relevance threshold
    passed_grades = sum(1 for doc in state["documents"] if doc.get("relevant", False))
    if passed_grades / len(state["documents"]) < 0.5:
        return "rewrite_query"
        
    return "generate_response"
```

Next, configure your graph routing to direct execution to a query-rewriting node if retrieved documents fail quality thresholds. When the conditional edge returns `