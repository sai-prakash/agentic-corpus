# unity-ontology

Enterprise agents fail when each one builds its own partial map of the business. Unity Ontology (Databricks, announced 16 Dec 2026) folds that map into Unity Catalog so the same domains, tags and permissions govern both data and context. Modeled knowledge (curated Pages, Domains, Metric Views) ranks above learned Ontology Snippets harvested from queries, documents and connected systems. Any MCP-compatible agent can retrieve via ontology_search and ontology_get_asset_info, and can contribute drafts or feedback via ontology_create_page and ontology_submit_feedback; only domain owners publish. Ontology Manager is the GA control plane. An initial open-source implementation ships on the ontology branch of unitycatalog/unitycatalog with a Streamable HTTP MCP endpoint, CRUD APIs and RDF/OWL interchange. On a Turing enterprise benchmark, Genie grounded in the ontology answered 91% of business questions correctly while using less than half the tokens of two frontier agents that lacked it.

Contrast: shared business context is not a side index that agents must keep in sync. It is the catalog itself, with MCP as the bidirectional, permissioned interface.

Sources: Databricks blog (16 Dec 2026); Unity Catalog OSS ontology branch and docs; Zaharia announcement on X; Microsoft Learn Unity Ontology MCP tools.

Heat: 5.

Lab: start the knowledge demo from the ontology branch, point an MCP client at the local endpoint, query a sample domain, draft a page that encodes a new business rule, and verify that only a curator can publish it while other agents immediately see the published version.
