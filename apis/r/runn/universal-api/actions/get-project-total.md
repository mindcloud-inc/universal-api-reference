# Runn: Get Project Total



```
POST https://connect.mindcloud.co/v2/universal/apps/runn/actions/get-project-total/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Runn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runn/actions/get-project-total/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/runn/actions/get-project-total/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Runn project ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billableMinutes": 1,
      "id": 1,
      "nonBillableMinutes": 1,
      "totalMinutes": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billableMinutes` | number | Total billable minutes. |
| `id` | number | Project ID. |
| `nonBillableMinutes` | number | Total non-billable minutes. |
| `totalMinutes` | number | Total minutes. |

## Native endpoint

Through the native Runn API, this operation is `GET /reports/totals/projects/{{projectId}}` (base URL `https://api.runn.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-total.md) for the provider-specific parameters and requirements.

