# Optimization Plan

This document outlines a list of possible upgrades and optimizations for the AI Council and Dev Team application. The goal is to improve performance, reliability, code quality, and feature set.

## 1. Architecture & Performance

*   **Parallel Execution for Council Members**:
    *   **Current State**: The `agno.team.Team` execution model for the council might be sequential (checking `agno` documentation or behavior would confirm this, but generally, orchestrators often query agents one by one or in batches).
    *   **Optimization**: Ensure that the 6 voting members (Tech Architect, VC, UX Designer, Security Auditor, Product Owner, Contrarian) are queried in parallel. This would significantly reduce the total latency of the council's evaluation.
    *   **Implementation**: Use `asyncio.gather` or a similar mechanism if the framework supports it, or wraps agent calls in concurrent tasks.

*   **Parallel Execution for Dev Team (Frontend/Backend)**:
    *   **Current State**: The Dev Team pipeline runs strictly sequentially: Architect -> Backend -> Frontend -> DevOps.
    *   **Optimization**: After the Architect has defined the API specification, the Backend and Frontend developers could potentially work in parallel. The Frontend developer needs the *API Interface*, not necessarily the *Backend Implementation*.
    *   **Implementation**: Split the pipeline after the Architect step. Run Backend and Frontend agents concurrently. A synchronization step would be needed before DevOps to ensure both parts are complete and valid.

*   **Caching**:
    *   **Current State**: Every request triggers a full re-evaluation by LLMs.
    *   **Optimization**: Implement a caching layer (e.g., Redis or in-memory) for identical or highly similar ideas.
    *   **Benefit**: Saves API costs and drastically reduces response time for repeated queries.

*   **Streaming Responses**:
    *   **Current State**: The API returns the final result after the entire process is complete.
    *   **Optimization**: Implement Server-Sent Events (SSE) or WebSockets to stream partial results to the client. For example, show the "Tech Architect" analysis as soon as it's ready, rather than waiting for the whole council.

## 2. Reliability & Stability

*   **Robust Error Handling & Recovery**:
    *   **Current State**: Basic retry logic exists for rate limits, but if an agent generates invalid code or fails a task, there's no intelligent recovery.
    *   **Optimization**: Implement a feedback loop. If the "Build" step fails, feed the error log back to the responsible agent (Backend/Frontend) to fix the code.
    *   **Implementation**: Add a `Fixer` agent or a recursive step in the pipeline.

*   **Input Validation & Sanitization**:
    *   **Current State**: User input is passed directly to prompts.
    *   **Optimization**: enhanced validation of user inputs to prevent prompt injection attacks or irrelevant queries processing.

*   **Rate Limit Management**:
    *   **Current State**: Simple exponential backoff.
    *   **Optimization**: Implement a more sophisticated token bucket or semaphore system to manage API quotas globally across all agents, preventing "429 Too Many Requests" errors more effectively.

## 3. Features & Capabilities

*   **Dynamic Model Selection**:
    *   **Current State**: Models are hardcoded in `settings` (e.g., `council_gemini_model`).
    *   **Optimization**: Allow dynamic selection of models based on task complexity or user preference. For example, use a faster/cheaper model for simple tasks and a more powerful one for the Architect.
    *   **Implementation**: Update `_create_gemini_model` to accept model parameters or read from a more granular configuration.

*   **Context Management**:
    *   **Current State**: Large prompts are passed between agents in the Dev Team.
    *   **Optimization**: Use a shared state manager or a database to store intermediate artifacts (Architecture Spec, API Spec) instead of passing full text in prompts. This reduces token usage and the risk of hitting context limits.

*   **Decoupled GitHub Integration**:
    *   **Current State**: GitHub publishing is embedded in the pipeline.
    *   **Optimization**: Make GitHub integration an optional post-processing step. Allow users to download the zip file of the project directly without publishing to GitHub.

*   **Sandboxed Execution**:
    *   **Current State**: Agents execute shell commands directly on the host (container).
    *   **Optimization**: Run agent-generated code and build commands in isolated, ephemeral containers (e.g., Docker-in-Docker or gVisor) to prevent malicious code from affecting the host system.

## 4. DevOps & Observability

*   **Tracing & Monitoring**:
    *   **Current State**: Basic logging.
    *   **Optimization**: Integrate OpenTelemetry to trace requests through the multi-agent system. Visualizing the "chain of thought" and execution time of each agent would be invaluable for debugging and performance tuning.

*   **Cost Tracking**:
    *   **Optimization**: Track token usage per request and per agent to calculate the cost of each "Council Meeting" or "PoC Build".

*   **CI/CD for Agents**:
    *   **Optimization**: Implement an evaluation pipeline (Evals) to test agent performance. Use a dataset of sample ideas and verify that the agents produce high-quality outputs (valid JSON, correct code, reasonable decisions).

## 5. Code Quality & Maintainability

*   **Typed Tools**:
    *   **Optimization**: Enhance the `FileTools` and `ShellTools` with stricter typing and validation. Ensure that file paths are always within the workspace (prevent path traversal).

*   **Prompt Engineering**:
    *   **Current State**: Long, monolithic prompts.
    *   **Optimization**: Refactor prompts into modular templates. Use "Chain of Thought" explicitly in prompts to guide agents through complex reasoning steps.

*   **Testing**:
    *   **Optimization**: Add unit tests for the orchestrator logic and integration tests for the full pipeline (mocking LLM responses).
