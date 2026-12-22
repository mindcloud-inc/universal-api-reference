# KleverKey: Get Lock



```
POST https://connect.mindcloud.co/v2/universal/apps/kleverKey/actions/get-lock/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KleverKey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kleverKey/actions/get-lock/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": 1,
    "lockId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kleverKey/actions/get-lock/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": 1,
      "lockId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | number | yes |  |
| `lockId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "displayName": "Ava Chen",
      "id": 1,
      "lockHexId": "string",
      "name": "Ava Chen",
      "organizationId": 1,
      "physicalState": 1,
      "state": 1,
      "timezone": "string",
      "type": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `displayName` | string |  |
| `id` | number |  |
| `lockHexId` | string |  |
| `name` | string |  |
| `organizationId` | number |  |
| `physicalState` | number |  |
| `state` | number |  |
| `timezone` | string |  |
| `type` | number |  |

## Native endpoint

Through the native KleverKey API, this operation is `GET /api/v1/organizations/:organizationId/locks/:lockId` (base URL `https://api.kleverkey.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lock.md) for the provider-specific parameters and requirements.

