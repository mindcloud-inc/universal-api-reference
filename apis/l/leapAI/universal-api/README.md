# <img src="https://images.mindcloud.co/apps/icons/leap-ai_1775493959418.png" alt="Leap AI logo" width="28" height="28"> Leap AI: Universal API

Run published workflows and retrieve Leap workflow run results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leapAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tryleap.ai
- **Vendor API docs:** https://docs.tryleap.ai/api-reference/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Workflow Run](actions/get-workflow-run.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leapAI/actions/get-workflow-run/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowRunId": "runv2_8R8jNYkpBVLI4FqCJiJ5"
  }
}'
```

## Actions (2)

### Workflow Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Run](actions/get-workflow-run.md) | read | Retrieves a workflow run from Leap AI. |
| [Run Workflow](actions/run-workflow.md) | create | Runs a published workflow in Leap AI. |

