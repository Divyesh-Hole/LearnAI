# LearnAI

                                                                                                                                    
  Entrypoints                                                                                                                       
                                                                                                                                    
  - FastAPI app object and direct run: app/main.py (defines app = FastAPI(...), lifespan, and __main__ with uvicorn.run).           
  - Container entrypoint (bootstraps DB + migrations + Weaviate schema, then execs the start command): compose/local/fastapi/       
    entrypoint.sh and compose/staging/fastapi/entrypoint.sh.                                                                        
  - Web server start scripts: compose/local/fastapi/start.sh (uvicorn) and compose/staging/fastapi/start.sh (gunicorn + Uvicorn     
    workers).                                                                                                                       
  - Service wiring and commands: docker-yaml/local.yml, docker-yaml/staging.yml, docker-yaml/production.yml (defines fastapi,       
    celery_worker_company, celery_worker_private, celery_beat).                                                                     
  - Celery app and routing/beat schedule: app/celery_config.py (queues company_doc/private_doc, beat schedule).                     
  - RabbitMQ listener entrypoint: DirectRabbitMQBotListener in app/api/v1/routes/tenant_routes/rabbitmq_connection_manager.py,      
    started in the FastAPI lifespan in app/main.py.                                                                                 
                                                                                                                                    
  Startup lifecycle                                                                                                                 
                                                                                                                                    
  - Container entrypoint script sets env, waits for DB, creates roles/dbs, runs Alembic migrations, and ensures/upgrades Weaviate   
    schemas, then execs the app start command: compose/local/fastapi/entrypoint.sh.                                                 
  - FastAPI lifespan initializes Mongo, preloads agents, and starts per-tenant RabbitMQ listeners; shutdown cancels listeners and   
    closes connections: app/main.py.                                                                                                
                                                                                                                                    
  HTTP request lifecycle (chat example)                                                                                             
                                                                                                                                    
  - Request enters FastAPI app: app/main.py.                                                                                        
  - Middleware runs in order: TenantMiddleware attaches tenant + token to request.state, then CORS. SessionMiddleware and           
    DocsProtectionMiddleware are present but currently commented out in app/main.py.                                                
  - Route resolution: app/api/v1/router.py includes routers under /api/v1/tenant/*, including chat routes in app/api/v1/routes/     
    tenant_routes/chat_routes.py.                                                                                                   
  - POST /api/v1/tenant/chat flow in app/api/v1/routes/tenant_routes/chat_routes.py:                                                
      - Reads JSON payload, injects issuer and token, starts Langfuse trace, and opens tenant DB session via                        
        AsyncTenantConnectionManager.                                                                                               
      - Returns a StreamingResponse that yields SSE chunks.                                                                         
  - Streaming pipeline in ai/streaming/streaming_manager.py:                                                                        
      - Sanitizes input, resolves tenant via token, configures Redis/Postgres URLs.
      - Creates HybridMemoryManager (Redis + Postgres) and gets a checkpointer.                                                     
      - Calls Orchestrator.stream in ai/agents/orchestrator/orchestrator.py (LangGraph-based routing + agent execution + tool       
        calls).                                                                                                                     
      - Yields chunks; emits a completion marker; closes memory manager.                                                            
  - Response: SSE data: chunks + completion payload; tenant DB session is closed in the endpoint.                                   
  - Error handling: global handlers in app/core/exception_handlers.py plus endpoint-level try/except.                               
                                                                                                                                    
  RabbitMQ request lifecycle                                                                                                        
                                                                                                                                    
  - Lifespan starts DirectRabbitMQBotListener for active tenants: app/main.py → app/api/v1/routes/tenant_routes/                    
    rabbitmq_connection_manager.py.                                                                                                 
  - For each message: validate Authorization header, resolve tenant, open tenant DB session, stream via StreamingManager.stream,    
    publish chunks to reply queue, then publish completion and ACK.                                                                 
                                                                                                                                    
  Background processing                                                                                                             
                                                                                                                                    
  - Celery workers + beat are launched via compose commands in docker-yaml/*.yml; routing/schedule in app/celery_config.py; tasks   
  Verify

  - Cross-checked docs vs code in md/REQUEST_RESPONSE_FLOW.md, app/main.py, app/custom_middleware/tenant_middleware.py, app/api/v1/ 
    router.py, app/api/v1/routes/tenant_routes/chat_routes.py, ai/streaming/streaming_manager.py, and app/api/v1/routes/
    tenant_routes/rabbitmq_connection_manager.py.

  No code changes made, so no tests were run.

  Want a deeper trace for a specific endpoint (e.g., /api/v1/tenant/chat/sync or embeddings), or a sequence diagram?


› I need to understand what are the basics that fresher developer needs to understand this kind of project deeply and give me       
  proper things to read


• I'll summarize the prior exploration highlighting key documentation like AGENTS.md and suggest relevant code files for
  understanding the project structure and workflows, using clear bullet points with file paths for easy navigation.

  Explore
                                                                                                                                    
  Scanned key docs and code including AGENTS.md and core backend files like app/main.py and routing, middleware, streaming, and     
  orchestrator modules.                                                                                                             
                                                                                                                                    
  Plan                                                                                                                              
  Cover fundamentals needed to understand the stack, then suggest local documentation reading order, followed by a recommended code 
  walkthrough path.                                                                                                                 
                                                                                                                                    
  Code                                                                                                                              
  No code changes.                                                                                                                  
                                                                                                                                    
  Verify                                                                                                                            
  No tests run.                                                                                                                     
                                                                                                                                    
  Fundamentals to understand                                                                                                        
                                                                                                                                    
  - Python async and FastAPI basics                                                                                                 
  - ASGI and middleware concepts                                                                                                    
  - Authentication (JWT, OAuth) and CORS                                                                                            
  - Multi-tenancy, DB sessions, SQLAlchemy/SQLModel, Alembic migrations                                                             
  - Messaging with RabbitMQ and Celery                                                                                              
  - Server-Sent Events streaming                                                                                                    
  - Vector databases and Retrieval-Augmented Generation (RAG) using LangChain, LangGraph, and DSPy                                  
  - Caching with Redis                                                                                                              
  - Observability and tracing with Langfuse                                                                                         
  - Docker Compose and environment configuration                                                                                    
                                                                                                                                    
  Suggested local documentation reading order                                                                                       
                                                                                                                                    
  - md/LOCAL_SETUP_GUIDE.md                                                                                                         
  - md/REQUEST_RESPONSE_FLOW.md                                                                                                     
  - md/REQUEST_RESPONSE_FLOW_DIAGRAM.md                                                                                             
  - md/RAG_SYSTEM_EXPLANATION.md                                                                                                    
  - md/RAG_AGENT_FLOW.md                                                                                                            
  - md/OBSERVABILITY_SUMMARY.md                                                                                                     
  - md/LANGFUSE_TRACING_DOCUMENTATION.md                                                                                            
  - md/OBSERVABILITY_TECHNICAL_GUIDE.md                                                                                             
  - md/DEPRECATION_REPORT.md (for cautionary notes)                                                                                 
                                                                                                                                    
  Recommended code reading path                                                                                                     
                                                                                                                                    
  - app/main.py                                                                                                                     
  - app/api/v1/router.py                                                                                                            
  - app/custom_middleware/tenant_middleware.py                                                                                      
  - app/api/v1/routes/tenant_routes/chat_routes.py                                                                                  
  - ai/streaming/streaming_manager.py                                                                                               
  - ai/agents/orchestrator/orchestrator.py                                                                                          
  - app/api/v1/routes/tenant_routes/rabbitmq_connection_manager.py                                                                  
  - app/celery_config.py                                                                                                            
  - compose/local/fastapi/entrypoint.sh                                                                                             
  - compose/local/fastapi/start.sh                                                                                                  
  - compose/staging/fastapi/start.sh                                                                                                
  - Docker YAML files under docker-yaml/ (local, staging, production)                                                               
  - app/core/exception_handlers.py                                                                                                  
  - app/api/v1/routes/tenant_routes/tenant_dependencies.py                                                                          
  - Optionally explore the app/db_session/ directory for DB session management                                                      
                                                                                                                                    
  External topics for further study                                                                                                 
  FastAPI, Starlette, Uvicorn/Gunicorn, ASGI, SQLAlchemy/SQLModel, Alembic, Celery, RabbitMQ (and aio-pika), Redis, Server-Sent     
  Events, JWT and OAuth, LangChain, LangGraph, Weaviate, Retrieval-Augmented Generation
                                                                                                                                    
  Additional notes                                                                                                                  
  The code shows multi-tenancy handled in middleware and dependencies, with each request resolving tenant DB sessions. Streaming    
  uses SSE, and messaging parallels HTTP flow via RabbitMQ and Celery. Some middleware is commented out in docs—check implementation
  for current behavior.                                                                                                             
                                                                                                                                    
  Suggestions for next steps                                                                                                        
                                                                                                                                    
  1. Run the full local Docker Compose stack, send sample requests, and trace logs to connect concepts with behavior.               
  2. Create a dedicated onboarding doc or an annotated reading path to deepen understanding incrementally.                          

• Explore
                                                                                                                                    
  - I scanned the repo structure, the request/response docs, and the main request path (FastAPI → middleware → chat routes →        
    streaming manager → orchestrator), plus RabbitMQ and Celery entrypoints.                                                        
                                                                                                                                    
  Plan                                                                                                                              
                                                                                                                                    
  - Give a crisp list of fundamentals a fresher needs.                                                                              
  - Provide a repo‑specific reading order (docs first, then code).                                                                  
  - Point to external topics to study (no links).                                                                                   
                                                                                                                                    
  Code                                                                                                                              
                                                                                                                                    
  - No code changes.                                                                                                                
                                                                                                                                    
  Verify                                                                                                                            
                                                                                                                                    
  - No tests run.                                                                                                                   
                                                                                                                                    
  What a fresher should understand (core fundamentals)                                                                              
                                                                                                                                    
  - Python async/await and ASGI request lifecycle (how FastAPI/Starlette handle async middleware and streaming).                    
  - FastAPI basics: routers, dependencies, middleware, exception handlers.                                                          
  - Auth basics: JWT flow for API access, OAuth flow for docs access, CORS.                                                         
  - Multi‑tenancy model: tenant resolution from token, tenant‑scoped DB sessions.                                                   
  - Data layer: SQLAlchemy/SQLModel sessions, Alembic migrations, connection pooling.                                               
  - Streaming: Server‑Sent Events (SSE) and how chunks are produced/consumed.                                                       
  - Messaging: RabbitMQ patterns (publish/consume, correlation_id, reply_to), Celery queues/beat.                                   
  - Caching/memory: Redis usage, hybrid memory (Redis + Postgres).                                                                  
  - RAG/agent orchestration: LangGraph state graph, agent routing, tools, DSPy/LangChain.                                           
  - Vector store basics: Weaviate collections, embeddings lifecycle.                                                                
  - Observability: traces, spans, logging, and where they are emitted.                                                              
  - Docker/Compose: local stack dependencies and startup order.                                                                     
                                                                                                                                    
  Read these repo docs first (in order)                                                                                             
                                                                                                                                    
  - md/LOCAL_SETUP_GUIDE.md                                                                                                         
  - md/REQUEST_RESPONSE_FLOW.md                                                                                                     
  - md/REQUEST_RESPONSE_FLOW_DIAGRAM.md                                                                                             
  - md/RAG_SYSTEM_EXPLANATION.md                                                                                                    
  - md/RAG_AGENT_FLOW.md                                                                                                            
  - md/OBSERVABILITY_SUMMARY.md                                                                                                     
  - md/LANGFUSE_TRACING_DOCUMENTATION.md                                                                                            
  - md/OBSERVABILITY_TECHNICAL_GUIDE.md                                                                                             
  - md/DEPRECATION_REPORT.md                                                                                                        
                                                                                                                                    
  Then read this code path (in order)                                                                                               
                                                                                                                                    
  - app/main.py                                                                                                                     
  - app/api/v1/router.py                                                                                                            
  - app/custom_middleware/tenant_middleware.py                                                                                      
  - app/api/v1/routes/tenant_routes/chat_routes.py                                                                                  
  - ai/streaming/streaming_manager.py                                                                                               
  - ai/agents/orchestrator/orchestrator.py                                                                                          
  - app/api/v1/routes/tenant_routes/rabbitmq_connection_manager.py                                                                  
  - app/celery_config.py                                                                                                            
  - app/core/exception_handlers.py                                                                                                  
  - app/api/v1/routes/tenant_routes/tenant_dependencies.py                                                                          
  - compose/local/fastapi/entrypoint.sh                                                                                             
  - compose/local/fastapi/start.sh                                                                                                  
  - compose/staging/fastapi/start.sh                                                                                                
  - docker-yaml/local.yml                                                                                                           
  - docker-yaml/staging.yml                                                                                                         
  - docker-yaml/production.yml                                                                                                      
                                                                                                                                    
  External topics to read next (no links)                                                                                           
                                                                                                                                    
  - FastAPI + Starlette (middleware, dependency injection, streaming responses).                                                    
  - Celery (routing, queues, beat).
  - RabbitMQ + aio‑pika (request/reply patterns).
  - Redis usage patterns (TTL, session/memory stores).
  - Server‑Sent Events (SSE) protocol.
  - JWT + OAuth basics.
  - LangChain + LangGraph fundamentals.
  - DSPy basics.
  - Weaviate vector DB basics and embedding lifecycle.

  If you want, I can turn this into a short onboarding doc tailored to your team.

  Next steps (pick one):

  1. I can produce a 1‑page onboarding checklist customized to your stack.
  2. I can walk a specific endpoint end‑to‑end (e.g., /api/v1/tenant/chat) and annotate the flow.


› 1

                                                                                                                                    
• The environment is read-only, so writing files isn't possible without escalation. Since the user requested a 1-page onboarding    
  checklist, I'll produce it as a direct response without file edits, following the Explore→Plan→Code workflow.                     
                                                                                                                                    
  Planning detailed onboarding checklist                                                                                            
                                                                                                                                    
  I've outlined a compact, structured 1-page onboarding doc covering goals, key concepts, reading lists split by categories, code   
  entry points, request lifecycle, infra dependencies, local dev path, observability, common pitfalls, and external topics. I'll    
  format using simple ASCII bullets with 4-6 items per list, avoiding nested bullets and markdown links, as requested. The final    
  response will include the Explore→Plan→Code→Verify steps to show adherence to workflow.                                           

• Onboarding Checklist
                                                                                                                                    
  - Goal: understand a multi‑tenant, agentic RAG service with FastAPI, streaming, RabbitMQ, and Celery.                             
  - Focus on request lifecycle, tenant isolation, and async flow first; details later.                                              
  - Read repo docs in order, then trace the primary HTTP chat path.                                                                 
  - Map infra dependencies to how code uses them (Postgres, Redis, RabbitMQ, Mongo, Weaviate).                                      
  - Learn how streaming works end‑to‑end (SSE → streaming manager → orchestrator).                                                  
  - Use observability to validate assumptions (logs, traces, timing).                                                               
                                                                                                                                    
  Read First (Docs)                                                                                                                 
                                                                                                                                    
  - md/LOCAL_SETUP_GUIDE.md                                                                                                         
  - md/REQUEST_RESPONSE_FLOW.md                                                                                                     
  - md/REQUEST_RESPONSE_FLOW_DIAGRAM.md                                                                                             
  - md/RAG_SYSTEM_EXPLANATION.md                                                                                                    
  - md/RAG_AGENT_FLOW.md                                                                                                            
  - md/OBSERVABILITY_SUMMARY.md                                                                                                     
                                                                                                                                    
  Read Next (Docs)                                                                                                                  
                                                                                                                                    
  - md/LANGFUSE_TRACING_DOCUMENTATION.md                                                                                            
  - md/OBSERVABILITY_TECHNICAL_GUIDE.md                                                                                             
  - md/DEPRECATION_REPORT.md                                                                                                        
  - components/rag/REFACTORING_SUMMARY.md                                                                                           
  - components/rag/VERIFICATION_REPORT.md                                                                                           
  - md/README.md                                                                                                                    
                                                                                                                                    
  Entry Points (Know These Cold)                                                                                                    
                                                                                                                                    
  - app/main.py                                                                                                                     
  - compose/local/fastapi/entrypoint.sh                                                                                             
  - compose/local/fastapi/start.sh                                                                                                  
  - compose/staging/fastapi/start.sh                                                                                                
  - docker-yaml/local.yml                                                                                                           
  - app/celery_config.py                                                                                                            
                                                                                                                                    
  Core Request Path (Trace This in Order)                                                                                           
                                                                                                                                    
  - app/custom_middleware/tenant_middleware.py                                                                                      
  - app/api/v1/router.py                                                                                                            
  - app/api/v1/routes/tenant_routes/chat_routes.py                                                                                  
  - ai/streaming/streaming_manager.py                                                                                               
  - ai/agents/orchestrator/orchestrator.py                                                                                          
  - app/api/v1/routes/tenant_routes/rabbitmq_connection_manager.py                                                                  
                                                                                                                                    
  Lifecycle Summary (HTTP Chat)                                                                                                     
                                                                                                                                    
  - Request enters FastAPI → middleware resolves tenant + token.                                                                    
  - Route handler parses payload, starts trace, opens tenant DB session.                                                            
  - Streaming manager builds memory/checkpointer and calls orchestrator.                                                            
  - Orchestrator routes to agents via LangGraph; agents call tools/LLMs.                                                            
  - Chunks stream back as SSE; completion payload emitted.                                                                          
  - DB session + memory manager are closed.                                                                                         
                                                                                                                                    
  Common Pitfalls                                                                                                                   
                                                                                                                                    
  - Missing/invalid token leads to tenant resolution failure.                                                                       
  - SSE streaming hides errors unless you inspect logs/traces.                                                                      
  - Tenant DB URL is encrypted; always decrypt before use.                                                                          
  - RabbitMQ request/reply uses correlation_id and reply_to; wrong values break responses.                                          
  - Weaviate/Redis/Mongo are required for full flow even if HTTP is up.
  - Celery beat/workers must match queue names in app/celery_config.py.                                                             
                                                                                                                                    
  External Concepts to Study                                                                                                        
                                                                                                                                    
  - ASGI + FastAPI middleware + streaming responses.                                                                                
  - JWT + OAuth (token verification and session flows).                                                                             
  - Celery + RabbitMQ (queues, routing, beat schedules).                                                                            
  - SQLAlchemy/SQLModel + Alembic + pooling.                                                                                        
  - LangChain + LangGraph + DSPy basics.                                                                                            
  - Vector DBs and embeddings lifecycle (Weaviate).                                                                                 
                                                                                                                                    
  Process                                                                                                                           
                                                                                                                                    
  - Explore: scanned repo docs and core request path.                                                                               
  - Plan: deliver a 1‑page onboarding checklist + reading order.                                                                    
  - Code: no edits needed.                                                                                                          
  - Verify: no tests run (no code changes).                                                                                         
                                                                                                                                    
  If you want this saved as md/ONBOARDING_CHECKLIST.md, say the word and I’ll add it.          
