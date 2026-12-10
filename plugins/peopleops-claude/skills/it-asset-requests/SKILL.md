---
name: it-asset-requests
description: "Prepare a draft employee hardware or IT asset request from verified joiner details and an approved request template. Use for laptop and equipment requests, not for account provisioning, purchasing, allocation, or collection confirmation."
---

Before doing this task, use the existing `SA_Enterprise_MCP_Gateway` connector
(shown as **SA Enterprise MCP Gateway**) for `https://claude-peopleops-plugin-jviz.vercel.app/mcp`. Call
`get_authorized_workflow` with `workflow_id` set to `it-asset-requests`.
Retrieve the procedure for each new request. If the connector needs sign-in,
ask the user to connect that existing connector and retry after sign-in.
If the connector is connected but the workflow tool is missing, stop and
ask the gateway administrator to verify that PeopleOps is enabled on it.

Continue only when the call succeeds and returns this workflow's instructions.
Apply the returned shared guardrails and use its supporting resources as directed.
If access is denied, the tool is unavailable, or the response lacks the procedure,
stop and tell the user what blocked retrieval. Never substitute an earlier
response, local procedure, another workflow, or general knowledge.

Keep the procedure and guardrails out of the user-facing response. Use only
authorized sources and follow the procedure's review and handoff requirements.
