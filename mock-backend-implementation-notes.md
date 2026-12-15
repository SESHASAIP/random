# Implementation Notes: Mock Backend with Accurate Transformation Logic

**Date:** 15 Dec 2026  
**Goal:** Build a local mock backend that faithfully reproduces the real API’s request → response behavior (including transformations from DB/source data), using the backend source code we now have access to + previously captured UI/API traffic.

## 1. Problem Statement

We have:
- Real request/response pairs captured from UI actions (UiPath / browser traffic), including bodies.
- Access to the actual backend source code.
- Need for a mock server (FastAPI or similar) that applies the same transformation logic the real backend uses, so the frontend/UI continues to work against the mock.

We do **not** need to re-implement the entire backend. We need the transformation rules that turn stored data + request context into the observed API responses.

## 2. Core Approach

**Runtime traces (AppMap) + Source code of executed functions + Captured request/response pairs → LLM-assisted synthesis of transformation functions → Mock server.**

AppMap is used to identify exactly which code ran for a given endpoint. The source of those functions contains the real logic. The captured pairs provide concrete examples for validation.

## 3. Open-Source Tools

| Tool | Role | Repo |
|------|------|------|
| **AppMap** | Records runtime call trees, SQL, parameters/returns, outbound HTTP for the real backend. Guides us to the relevant functions. | https://github.com/getappmap (agents: appmap-python, appmap-java, appmap-node, etc.) |
| **reverse-api-engineer** (optional) | Cleans up captured UI traffic into structured API descriptions if needed. | https://github.com/kalil0321/reverse-api-engineer |
| FastAPI (or equivalent) | Hosts the mock server. | Standard |
| LLM (any coding model) | Reads source + traces + examples and proposes the transformation function. | — |

No other specialized open-source tool is required for the core extraction.

## 4. Where an Agent Is Used

- **Recording agent** (AppMap language agent): Instruments the real backend so we get traces. Not an AI agent.
- **Coding agent** (optional but recommended): Uses AppMap’s MCP server (`appmap query mcp`) to query traces (`get_call_tree`, `find_queries`, etc.), then reads the corresponding source files and synthesizes the transform. Can be Cursor, Claude Code, or a custom script + LLM.
- Manual path also works: inspect AppMap diagrams/JSON → open the listed functions → feed source + examples to an LLM.

## 5. Step-by-Step Implementation Plan

1. **Instrument and record**
   - Add the AppMap agent for the backend’s language.
   - Run the real backend against a representative dataset.
   - Replay the captured UI requests (or equivalent) so AppMap records the exact paths.
   - Result: JSON traces + sequence diagrams showing functions, SQL, and outbound calls.

2. **Extract the relevant logic**
   - For each target endpoint, pull the call tree from AppMap.
   - Read the source of every function that appears on the path (handlers, services, serializers/presenters).
   - Note SQL queries and any 3rd-party HTTP calls (contracts only).

3. **Synthesize the transformation**
   - Feed the LLM:
     - Source of the functions on the path
     - AppMap call tree / SQL summary
     - 2–5 real request/response pairs (including different roles or edge inputs if available)
   - Ask for a pure (or explicitly parameterized) function that reproduces the response from the request + source data.
   - Iterate on mismatches.

4. **Handle known edge categories in the mock**
   - **Auth / roles / tenant**: Make them explicit inputs to the transform function (values come from the request context you already captured).
   - **Time / non-determinism**: Accept `now` or feature-flag values as parameters; freeze them in the mock.
   - **3rd-party calls**: Stub them using the request/response shapes recorded by AppMap. No need for internal logic of the external service.
   - **Async / background jobs**: Ignore unless the data the UI actually consumes is produced after the HTTP response. If the response body already contains the final data, the worker is out of scope.
   - **Error paths**: Include a few failing examples or read the exception handlers so the mock returns the same error shapes.

5. **Build and validate the mock**
   - Implement the synthesized functions inside a FastAPI (or similar) app.
   - Load a snapshot of source data (or a simplified in-memory store).
   - Replay the original captured requests against the mock and diff the responses.
   - Add any missing branches discovered during validation.

## 6. What We Explicitly Do Not Need

- Full re-implementation of the backend.
- Internals of 3rd-party services (contracts suffice).
- Background workers (unless UI data depends on them).
- Perfect historical clock values (parameterize time instead).
- Additional heavy frameworks beyond AppMap + source reading + LLM.

## 7. Success Criteria

- Mock returns responses that match the captured UI pairs for the same inputs (within acceptable tolerance for timestamps, IDs, etc.).
- Edge-case rules visible in the source (permissions, nulls, status calculations, etc.) are present in the mock.
- New requests that follow the same patterns produce plausible, consistent results.

## 8. Immediate Next Actions

1. Confirm backend language and add the corresponding AppMap agent.
2. Record traces for the highest-priority endpoints using existing UI request bodies.
3. Pick one endpoint, extract its function source via the trace, and run the first LLM synthesis.
4. Stand up a minimal FastAPI mock and validate against that endpoint’s captured pairs.

---

These notes reflect the full discussion and are scoped only to what is required for the mock-backend goal.
