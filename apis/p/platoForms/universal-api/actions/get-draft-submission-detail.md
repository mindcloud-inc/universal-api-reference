# PlatoForms: Get Draft Submission Detail

Retrieves draft submission details from PlatoForms.

```
POST https://connect.mindcloud.co/v2/universal/apps/platoForms/actions/get-draft-submission-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PlatoForms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/platoForms/actions/get-draft-submission-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "submission_identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/platoForms/actions/get-draft-submission-detail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "submission_identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `submission_identifier` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": {},
      "attachments_zip": {},
      "draft_url": "https://example.com",
      "form": {},
      "id": "string",
      "ip_address": "string",
      "published_form_revision": 1,
      "saved_date": "2026-05-07T12:00:00.000Z",
      "submit_data": [
        {}
      ],
      "submitter": {},
      "user_agent": "string",
      "workflow_id": "string",
      "workflow_step_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments` | object |  |
| `attachments_zip` | object |  |
| `draft_url` | string |  |
| `form` | object |  |
| `id` | string |  |
| `ip_address` | string |  |
| `published_form_revision` | number |  |
| `saved_date` | date |  |
| `submit_data` | array<object> |  |
| `submitter` | object |  |
| `user_agent` | string |  |
| `workflow_id` | string |  |
| `workflow_step_id` | string |  |

## Native endpoint

Through the native PlatoForms API, this operation is `GET /submission/draft/{{submission_identifier}}/` (base URL `https://api.platoforms.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-draft-submission-detail.md) for the provider-specific parameters and requirements.

