# Dotdigital: Get Campaign Send Status

Retrieves a campaign send status from Dotdigital by send ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/dotdigital/actions/get-campaign-send-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dotdigital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dotdigital/actions/get-campaign-send-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "842d81e8-c619-457f-bb77-ab6c4a17da39"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dotdigital/actions/get-campaign-send-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "842d81e8-c619-457f-bb77-ab6c4a17da39"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The GUID returned by the send campaign call. Example: `842d81e8-c619-457f-bb77-ab6c4a17da39`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Dotdigital API returns.

## Native endpoint

Through the native Dotdigital API, this operation is `GET /v2/campaigns/send/:id` (base URL `https://r2-api.dotmailer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-send-status.md) for the provider-specific parameters and requirements.

