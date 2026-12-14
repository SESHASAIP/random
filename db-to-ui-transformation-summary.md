# DB-to-UI Transformation Inference — Discussion Summary

## 1. Original Problem

You have:
- UiPath / browser traffic recordings (API requests + response bodies)
- Client-side JS
- Access to the SOURCE DB

You do **not** have backend code.

**Goal:** Build a mock backend that takes raw data from the SOURCE DB and transforms it into the exact shapes the UI expects (the response bodies you captured).

## 2. Early Suggestions and Conclusions

| Suggestion | Conclusion Reached |
|------------|--------------------|
| **PostgREST** | Helps expose DB tables/views as REST. Does **not** infer transformations. You still write the views yourself. Not useful for the core gap. |
| **Keploy** | Records traffic and generates tests/mocks. Record-and-replay only. Does not create transformation logic from DB. |
| **reverse-api-engineer** | Generates a clean typed client / structured description of the APIs from traffic. Useful for knowing the contract. Does **not** touch the DB or generate transformations. |
| **schema-crosswalk** | LLM proposes mappings constrained to a small grammar of primitives, then a deterministic engine runs them. Very limited. Pre-alpha. Does not solve real transformation logic. |
| **PyDI / LLMatch** | Academic schema matching. Can suggest field correspondences. Does not generate executable transformation logic. |
| **Jolt** | Declarative JSON-to-JSON transform library. You still have to write the spec. Does not infer it. |

**Overall Conclusion:** No open-source tool fully (or even substantially) solves “infer the transformation logic between SOURCE DB and captured API responses.”

## 3. Core Problem (Final Agreement)

The hard part is **not** generating endpoints or contracts.  
You already have the endpoints and response shapes from traffic.

The core unsolved problem is:

> Automatically (or semi-automatically) discovering and generating the **transformation logic** that turns raw SOURCE DB data into the exact response bodies the UI received.

## 4. Planned Use of reverse-api-engineer

You are planning to use **[reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)** on the UI/browser traffic side.

- It will turn the raw UiPath / browser recordings into clean, structured descriptions of each API (endpoints, request shapes, response shapes, auth, etc.).
- These clean descriptions will later be fed to the LLM (along with DB samples) so the transformation generation step has a clearer and more precise target to work against.

## 5. Conclusions About Tools

- Tools that only generate API contracts or do record-and-replay do not solve the transformation gap by themselves.
- Schema matchers and constrained mapping tools only handle simple field renames/casts.
- Nothing mature exists that looks at DB samples + real response examples and emits correct transformation code.

## 6. Direction We Moved To

Since no existing tool solves the transformation inference, the practical path is to **build your own agent** that uses an LLM to synthesize the transforms, then verifies them by executing against your real captured responses.

**reverse-api-engineer** is now part of the planned pipeline as the step that produces clean API descriptions for the LLM to use.

## 7. Current Status

- Problem is clearly defined.
- Existing open-source tools were evaluated and found insufficient for the transformation inference part.
- reverse-api-engineer will be used to create structured API descriptions from traffic.
- The remaining work is designing and building the agent that synthesizes the DB → response transformations, using those clean descriptions + paired examples.
