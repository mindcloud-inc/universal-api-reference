# ReadyCloud Suite: Get Tracking Detail

Retrieves a tracking entry from ReadyCloud Suite.

```
POST https://connect.mindcloud.co/v2/universal/apps/readyCloudSuite/actions/get-tracking-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ReadyCloud Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/readyCloudSuite/actions/get-tracking-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "boxPk": "string",
    "orderPk": "string",
    "orgPk": "string",
    "trackingPk": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/readyCloudSuite/actions/get-tracking-detail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "boxPk": "string",
      "orderPk": "string",
      "orgPk": "string",
      "trackingPk": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `boxPk` | string | yes | ReadyCloud box identifier. |
| `orderPk` | string | yes | ReadyCloud order identifier. |
| `orgPk` | string | yes | ReadyCloud organization identifier. |
| `trackingPk` | string | yes | ReadyCloud tracking event identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "location": "string",
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `description` | string |  |
| `location` | string |  |
| `status` | string |  |
| `url` | string |  |

## Native endpoint

Through the native ReadyCloud Suite API, this operation is `GET /api/v2/orgs/:orgPk/orders/:orderPk/boxes/:boxPk/tracking/:trackingPk/` (base URL `https://www.readycloud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tracking-detail.md) for the provider-specific parameters and requirements.

