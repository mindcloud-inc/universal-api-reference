# Lasso X: Get Network

Retrieves a person's professional network from Lasso X.

```
POST https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/get-network/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lasso X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/get-network/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lasso_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/get-network/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lasso_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lasso_id` | string | yes | Lasso ID, for example CVR-1-34580820. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "from": "2026-05-07T12:00:00.000Z",
          "ownership": {
            "from": 1,
            "to": 1
          },
          "relationType": "string",
          "role": "string",
          "sourceLassoId": "string",
          "sourceName": "Ava Chen",
          "targetLassoId": "string",
          "targetName": "Ava Chen",
          "to": "2026-05-07T12:00:00.000Z"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].from` | date |  |
| `[].ownership.from` | number |  |
| `[].ownership.to` | number |  |
| `[].relationType` | string |  |
| `[].role` | string |  |
| `[].sourceLassoId` | string | Network edge source entity identifier from the documented network graph response. |
| `[].sourceName` | string |  |
| `[].targetLassoId` | string | Network edge target entity identifier from the documented network graph response. |
| `[].targetName` | string |  |
| `[].to` | date |  |

## Native endpoint

Through the native Lasso X API, this operation is `GET /modules/network/:lassoId` (base URL `https://api.lassox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-network.md) for the provider-specific parameters and requirements.

