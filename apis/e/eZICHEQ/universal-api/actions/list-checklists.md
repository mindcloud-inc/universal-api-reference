# EZICHEQ: List Checklists

Retrieves checklists from EZICHEQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/eZICHEQ/actions/list-checklists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EZICHEQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eZICHEQ/actions/list-checklists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eZICHEQ/actions/list-checklists/run', {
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
| `after` | date | no |  |
| `after` | string | no |  |
| `createdAfter` | string | no |  |
| `page` | string | no |  |
| `createdAfter` | date | no |  |
| `page` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "date": "string",
      "error": "string",
      "request_method": "string",
      "request_uri": "string",
      "results": [
        {}
      ],
      "status": "string",
      "status_code": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `date` | string |  |
| `error` | string |  |
| `request_method` | string |  |
| `request_uri` | string |  |
| `results` | array<object> |  |
| `status` | string |  |
| `status_code` | number |  |

## Native endpoint

Through the native EZICHEQ API, this operation is `GET /checklist/v1` (base URL `https://api.ezicheq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-checklists.md) for the provider-specific parameters and requirements.

