# Wbiztool: List Verification Results

Retrieves verification results for a campaign in Wbiztool.

```
POST https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/list-verification-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wbiztool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/list-verification-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/list-verification-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | number | yes | Verification campaign ID to list results for. |
| `status` | string | no | Optional result status filter. |
| `limit` | number | no | Maximum number of results to return. |
| `offset` | string | no | Result offset for pagination. Pass numeric text such as 0, 25, or 50. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignId": 1,
      "campaignName": "Ava Chen",
      "checkedAt": "2026-05-07T12:00:00.000Z",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "number": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignId` | number |  |
| `campaignName` | string |  |
| `checkedAt` | date |  |
| `createdAt` | date |  |
| `id` | number |  |
| `number` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Wbiztool API, this operation is `GET /verification/results/` (base URL `https://wbiztool.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-verification-results.md) for the provider-specific parameters and requirements.

