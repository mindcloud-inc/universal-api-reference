# Adafruit IO: Create Data

Creates a data point in an Adafruit IO feed.

```
POST https://connect.mindcloud.co/v2/universal/apps/adafruitIO/actions/create-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Adafruit IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adafruitIO/actions/create-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "feedKey": "string",
    "value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adafruitIO/actions/create-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "feedKey": "string",
      "value": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `createdAt` | date | no |  |
| `ele` | number | no |  |
| `feedKey` | string | yes |  |
| `lat` | number | no |  |
| `lon` | number | no |  |
| `value` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Adafruit IO API returns.

## Native endpoint

Through the native Adafruit IO API, this operation is `POST /{{credentials.username}}/feeds/:feed_key/data` (base URL `https://io.adafruit.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-data.md) for the provider-specific parameters and requirements.

