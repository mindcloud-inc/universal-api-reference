# AppFollow: List Top Charts

Retrieves top chart results from AppFollow.

```
POST https://connect.mindcloud.co/v2/universal/apps/appFollow/actions/list-top-charts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AppFollow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appFollow/actions/list-top-charts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country": "string",
    "device": "string",
    "genre": "string",
    "date": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appFollow/actions/list-top-charts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "country": "string",
      "device": "string",
      "genre": "string",
      "date": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | yes | Country code. |
| `device` | string | yes | Device type. |
| `genre` | string | yes | Genre code. |
| `date` | string | yes | Date. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AppFollow API returns.

## Native endpoint

Through the native AppFollow API, this operation is `GET /api/v2/charts/topcharts` (base URL `https://api.appfollow.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-top-charts.md) for the provider-specific parameters and requirements.

