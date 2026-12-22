# Apideck: Consumer request counts

Retrieves consumer request counts from Apideck Vault.

```
POST https://connect.mindcloud.co/v2/universal/apps/apideck/actions/consumerrequestcountsall/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apideck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apideck/actions/consumerrequestcountsall/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "consumer_id": "{{credentials.consumerId}}",
    "start_datetime": "string",
    "end_datetime": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apideck/actions/consumerrequestcountsall/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "consumer_id": "{{credentials.consumerId}}",
      "start_datetime": "string",
      "end_datetime": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `consumer_id` | string | yes | Default: `{{credentials.consumerId}}`. |
| `start_datetime` | string | yes |  |
| `end_datetime` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aggregated_request_count": 1,
      "application_id": "string",
      "consumer_id": "string",
      "end_datetime": "string",
      "request_counts": {},
      "start_datetime": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aggregated_request_count` | number |  |
| `application_id` | string |  |
| `consumer_id` | string |  |
| `end_datetime` | string |  |
| `request_counts` | object |  |
| `start_datetime` | string |  |

## Native endpoint

Through the native Apideck API, this operation is `GET /vault/consumers/:consumer_id/stats` (base URL `https://unify.apideck.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/consumerrequestcountsall.md) for the provider-specific parameters and requirements.

