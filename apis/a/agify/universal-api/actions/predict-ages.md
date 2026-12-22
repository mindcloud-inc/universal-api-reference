# Agify: Predict Ages



```
POST https://connect.mindcloud.co/v2/universal/apps/agify/actions/predict-ages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agify/actions/predict-ages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "names[]": [
      "Ava Chen"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agify/actions/predict-ages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "names[]": ["Ava Chen"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `names[]` | array<string> | yes | Up to 10 names to predict in one request. Accepts multiple values as an array. |
| `country_id` | string | no | Optional ISO 3166-1 alpha-2 country code to scope every prediction in the batch. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Agify API returns.

## Native endpoint

Through the native Agify API, this operation is `GET /` (base URL `https://api.agify.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/predict-ages.md) for the provider-specific parameters and requirements.

