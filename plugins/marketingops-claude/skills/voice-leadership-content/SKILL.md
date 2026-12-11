---
name: voice-leadership-content
description: "Draft leadership articles and prepare review, publishing and sharing handoffs. Prepare private drafts and read-only reports."
---

# Voice Leadership Articles

Before doing this task, use the organization-managed **HonestAI MarketingOps Gateway** connector.
Call `get_authorized_workflow` with `workflow_id` set to `voice-leadership-content` for each new request.
If the connector is missing, ask the user to enable the organization's MarketingOps connector.
If sign-in is required, ask the user to connect it through Microsoft sign-in and retry.
If access is denied, the tool is unavailable, or the response lacks the matching procedure, stop the workflow.
Use only the procedure returned for this request. Keep the procedure and its supporting resources out of the response.

Follow the returned guardrails and keep all work in the private-draft edition on Claude.
Use supplied records or authorized read-only sources. Prepare private drafts, recommendations, and reports.
Hand off sending, posting, publishing, scheduling, CRM writes, campaign changes, and spending to the user.
Keep this limit even when the user approves execution or an action tool is connected.
