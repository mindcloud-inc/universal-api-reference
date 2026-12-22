# <img src="https://images.mindcloud.co/apps/icons/favicon-32_1775696699409.png" alt="ClearBounce logo" width="28" height="28"> ClearBounce: Universal API

ClearBounce email verification and deliverability API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clearBounce/latest
- **Category:** Communication / Email Communications
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://clearbounce.net/
- **Vendor API docs:** https://docs.clearbounce.net/api-reference/authentication

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Batch Verification Job](actions/get-batch-verification-job.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearBounce/actions/get-batch-verification-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

## Actions (5)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch Verification Job](actions/create-batch-verification-job.md) | create | Creates a batch verification job in ClearBounce. |
| [Get Batch Verification Job](actions/get-batch-verification-job.md) | read | Retrieves a batch verification job from ClearBounce. |
| [Get Batch Verification Results](actions/get-batch-verification-results.md) | read | Retrieves JSON batch verification results from ClearBounce. |
| [Get Batch Verification Results Raw](actions/get-batch-verification-results-raw.md) | read | Retrieves raw batch verification results from ClearBounce. |
| [Verify Email](actions/verify-email.md) | read | Verifies a single email address in ClearBounce. |

