# HIPAAtizer: List New Submissions

Retrieves new submissions from HIPAAtizer by workflow or location.

```
POST https://connect.mindcloud.co/v2/universal/apps/hIPAAtizer/actions/list-new-submissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HIPAAtizer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hIPAAtizer/actions/list-new-submissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hIPAAtizer/actions/list-new-submissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `request` | object | no | Optional raw request wrapper. Use `{}` when running without filters. |
| `request.locationIds` | list<string> | no | Optional location UUID filters. |
| `request.workflowIds` | list<string> | no | Optional workflow UUID filters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "createdAt": "string",
        "id": "string",
        "locationId": "string",
        "workflowId": "string"
      },
      "hasMore": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.createdAt` | string |  |
| `data.id` | string |  |
| `data.locationId` | string |  |
| `data.workflowId` | string |  |
| `hasMore` | boolean |  |

## Native endpoint

Through the native HIPAAtizer API, this operation is `POST /api/v1/api_key/submissions/unconfirmed_list` (base URL `https://app.hipaatizer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-new-submissions.md) for the provider-specific parameters and requirements.

