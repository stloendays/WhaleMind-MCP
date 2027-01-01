# WhaleMind MCP

A developer-facing interface for WhaleMind's public materials discovery and procurement-evidence workflows.

**Status: preview.** The current hosted WhaleMind integration exposes four public, read-only or draft-only tools. The scenario-comparison extension (v0.5.1) is under integration and has not been deployed as a remote MCP tool. This repository is the public developer entry point; it is not a mirror of the private product backend.

## What you can do today

| Tool | Purpose |
| --- | --- |
| `catalog_search` | Search publicly available material-grade and product records. |
| `catalog_evidence` | Inspect the evidence and source references for a catalog material. |
| `procurement_plan` | Screen an explicitly specified, non-confidential procurement scenario. |
| `procurement_rfq_draft` | Prepare an RFQ draft for review, never send it automatically. |

Explore [WhaleMind](https://whalemind.pages.dev) or its [hosted application](https://novachem-custom-materials.chattytoffee4.chatgpt.site). Instructions for a verified standalone MCP endpoint and supported authentication flows will be added after integration testing. No invented endpoint, credentials, or installation command is supplied.

## Example: material specification screening

A buyer can compare non-confidential waterborne coating specifications for the same destination, delivery basis and quantity. A source range that crosses the requested threshold remains a review item; a missing or unverified testing method is not proof of compliance. An entry absent from a displayed subset is not necessarily absent from the catalog.

See [example inputs](examples/procurement-plan.json). These examples are illustrative requests, not supplier quotations, safety certification, sourcing approvals, or a validated recommendation for a finished formulation.

## Responsible use

- Retain source citations, grade identity, test conditions, units and provenance.
- Verify regional safety documentation and sourcing requirements independently.
- Never submit private formulations, credentials, customer records or company-internal data.
- A quote must be obtained and independently confirmed; a draft does not contact a supplier.
- Public interfaces and examples are separate from commercially licensed datasets and the private production service.

## Roadmap

- Verified remote-client configuration and authentication.
- Scenario comparison and transparent evidence status.
- Reproducible client-side examples and security review.
- Clearly scoped public source license at release.

No private source, paid dataset, authentication secret or customer data is included. The product website remains independent of this repository. This repository does not imply endorsement by a university or supplier.
