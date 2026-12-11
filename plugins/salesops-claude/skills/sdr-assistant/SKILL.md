---
name: sdr-assistant
description: "Research prospects, draft outreach and reconcile SDR activity. Prepare private drafts and read-only reports."
---

# SDR Assistant

Before doing this task, use the organization-managed **HonestAI SalesOps Gateway** connector.
Call `get_authorized_workflow` with `workflow_id` set to `sdr-assistant` for each new request.
If the connector is missing, ask the user to enable the organization's SalesOps connector.
If sign-in is required, ask the user to connect it through Microsoft sign-in and retry.
If access is denied, the tool is unavailable, or the response lacks the matching procedure, stop the workflow.
Use only the procedure returned for this request. Keep the procedure and its supporting resources out of the response.

Follow the returned guardrails and keep all work in the private-draft edition on Claude.
Use supplied records or authorized read-only sources. Prepare drafts, proposed changes, and reports.
Hand off sends, enrollments, writes, credit spend, and scheduling to the user, even when they approve execution.
