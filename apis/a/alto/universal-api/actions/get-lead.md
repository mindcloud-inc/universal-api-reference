# Alto: Get Lead

Retrieves a lead from Alto by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-lead/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leadId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-lead/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leadId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leadId` | string | yes | Unique Alto lead identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": "string",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "enquiryDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "leadSource": "string",
      "leadStatus": "string",
      "modifiedDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string |  |
| `createdDate` | date |  |
| `enquiryDate` | date |  |
| `id` | string |  |
| `leadSource` | string |  |
| `leadStatus` | string |  |
| `modifiedDate` | date |  |

## Native endpoint

Through the native Alto API, this operation is `GET /leads/:leadId` (base URL `https://api.alto.zoopladev.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lead.md) for the provider-specific parameters and requirements.

