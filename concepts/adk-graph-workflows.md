# adk-graph-workflows

On 9 December 2026 Google announced ADK for Kotlin 2.0. The release ports the graph-based workflow runtime already available in ADK Python, TypeScript and Go to the JVM and Android. A workflow is itself a Node; an LlmAgent is a Node; a pure Kotlin suspending function becomes a typed `node<In, Out>`; tools and nested workflows can be mixed in the same graph. Data flows directly from one node’s output to the next node’s input. Execution runs on Kotlin coroutines, supports per-node timeouts and retries, can pause for human input via `requestInput`, emits OpenTelemetry spans, and includes an MCP toolset that works on both JVM and Android. Twenty-six workflow examples ship in the repository.

Contrast: graph workflows are not pure prompt-driven agent loops. Deterministic routing, code steps, retries and human gates live in the graph; the language model is called only on the nodes that actually need it. The same idea has been present in ADK Python since earlier in 2026; the Kotlin release makes the pattern a multi-language production SDK feature rather than a single-language experiment.

Sources: Guillaume Laforge, “Announcing ADK for Kotlin 2.0: Graph-Based Workflows and Production-Ready Agents for the JVM,” Google Developers Blog, 9 Dec 2026; google/adk-kotlin repository and 2.0.0 release notes; adk.dev/graphs documentation (Kotlin section); prior ADK Python / Go graph-workflow announcements and docs.

Heat: 5.

Lab: create a minimal ADK Kotlin project, define a two-node sequential workflow (LlmAgent that extracts a structured intent from a short user message, pure function node that formats a reply), run it, then re-implement the identical task as a single LlmAgent with the whole procedure in the system prompt. Measure tokens, latency and failure rate on a fixed set of 10 inputs. Note which steps you deliberately kept outside the model.
