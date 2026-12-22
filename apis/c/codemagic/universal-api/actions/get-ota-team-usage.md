# Codemagic: Get OTA Team Usage

Retrieves over-the-air update usage for a Codemagic team.

```
POST https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-ota-team-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codemagic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-ota-team-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-ota-team-usage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | Codemagic team identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `periodFrom` | date | no | Optional usage-period start timestamp or date. |
| `periodTo` | date | no | Optional usage-period end timestamp or date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {},
      "series": [
        {}
      ],
      "summary": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta` | object |  |
| `series` | array<object> |  |
| `summary` | array<object> |  |

## Native endpoint

Through the native Codemagic API, this operation is `GET /api/v3/over-the-air-updates/:team_id/usage` (base URL `https://codemagic.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ota-team-usage.md) for the provider-specific parameters and requirements.

