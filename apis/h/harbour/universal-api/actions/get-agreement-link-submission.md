# Harbour: Get Agreement Link Submission

Retrieves a specific agreement link submission from Harbour.

```
POST https://connect.mindcloud.co/v2/universal/apps/harbour/actions/get-agreement-link-submission/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harbour `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harbour/actions/get-agreement-link-submission/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agreement_link_id": "ng3E2dsKK",
    "submission_id": "AGREESUBMISSION-123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harbour/actions/get-agreement-link-submission/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agreement_link_id": "ng3E2dsKK",
      "submission_id": "AGREESUBMISSION-123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agreement_link_id` | string | yes | Agreement link identifier. Example: `ng3E2dsKK`. |
| `submission_id` | string | yes | Specific submission identifier. Example: `AGREESUBMISSION-123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "submission": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `submission` | object |  |

## Native endpoint

Through the native Harbour API, this operation is `GET https://api.harbourshare.com/v1/agreement_links/:agreement_link_id/submissions/:submission_id` (base URL `https://api.myharbourshare.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agreement-link-submission.md) for the provider-specific parameters and requirements.

