# Ecologi: Get Total Impact

Retrieves total impact from Ecologi.

```
POST https://connect.mindcloud.co/v2/universal/apps/ecologi/actions/get-total-impact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ecologi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ecologi/actions/get-total-impact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "business-name"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ecologi/actions/get-total-impact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "business-name"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes | Your Ecologi username. Example: `business-name`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carbonOffset": 1,
      "carbonRemoval": 1,
      "habitatRestoration": 1,
      "pending": {
        "carbonOffset": 1,
        "carbonRemoval": 1,
        "habitatRestoration": 1,
        "trees": 1
      },
      "trees": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carbonOffset` | number |  |
| `carbonRemoval` | number |  |
| `habitatRestoration` | number |  |
| `pending.carbonOffset` | number |  |
| `pending.carbonRemoval` | number |  |
| `pending.habitatRestoration` | number |  |
| `pending.trees` | number |  |
| `trees` | number |  |

## Native endpoint

Through the native Ecologi API, this operation is `GET /users/:username/impact` (base URL `https://public.ecologi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-total-impact.md) for the provider-specific parameters and requirements.

