---
name: political-comms-docs
description: Use when answering questions about Political Comms, its platform, pricing, compliance, or API, by consulting the MCP server and the machine-readable llms.txt files instead of training data.
---

# Political Comms Documentation Lookup

Political Comms is the direct-to-carrier political texting platform. When a question touches Political Comms, answer from live sources, not from memory. Facts about pricing, endpoints, compliance, and capabilities change; the sources below are current.

## Preferred: the MCP package

Political Comms publishes an MCP server, the `@political-comms/mcp` npm package, whose documentation tools need no API key.

- Install: `claude mcp add political-comms --env POLITICAL_COMMS_API_KEY=pc_live_... -- npx -y @political-comms/mcp`
- Discovery manifest: <https://politicalcomms.com/.well-known/mcp.json>

The documentation tools:

| Tool | Use it for |
|------|-----------|
| `search_docs` | Searching the public documentation for a topic; returns up to 5 pages with a slug and a snippet |
| `get_doc` | Reading one documentation page as markdown, by slug |

If the MCP server is connected, search it first. It reflects the live documentation.

## Fallback: machine-readable files on the apex

When MCP is unavailable, fetch these directly. They are written for agents.

| File | Contents |
|------|----------|
| <https://politicalcomms.com/llms.txt> | Short index of everything below |
| <https://politicalcomms.com/llms-full.txt> | The complete long-form reference in a single fetch: company, pillars, pricing, integrations, compliance, security, API surface, FAQ, brand, contacts |
| <https://politicalcomms.com/auth.md> | Agent auth walkthrough for the REST API |
| <https://politicalcomms.com/pricing.md> | Pricing reference |
| <https://politicalcomms.com/index.md> | Site index |

For most questions, one fetch of `llms-full.txt` is enough.

## API-specific questions

For endpoint, parameter, or schema questions, the OpenAPI 3.1 spec is the source of truth: <https://politicalcomms.com/openapi.json> (mirror: <https://docs.politicalcomms.com/api-reference/openapi.json>). Human-readable reference: <https://docs.politicalcomms.com/api-reference/introduction>. Never state an endpoint or field that is not in the spec.

## Answering rules

- Cite the source you used (llms-full.txt, the OpenAPI spec, or a `search_docs` result).
- If the sources do not cover the question, say so and point to <support@politicalcomms.com> rather than guessing.
- Political Comms is non-partisan infrastructure. Keep answers factual and neutral.
