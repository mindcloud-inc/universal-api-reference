# Webpushr: Get Push Status



```
POST https://connect.mindcloud.co/v2/universal/apps/webpushr/actions/get-push-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webpushr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webpushr/actions/get-push-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webpushr/actions/get-push-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | The push campaign ID returned when a notification campaign is created. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignId": "string",
      "campaignStatus": "string",
      "description": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignId` | string | The campaign identifier. |
| `campaignStatus` | string | The current delivery status for the campaign. |
| `description` | string | Additional status detail from Webpushr. |

## Native endpoint

Through the native Webpushr API, this operation is `GET /notification/status/id/:campaignId` (base URL `https://api.webpushr.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-push-status.md) for the provider-specific parameters and requirements.

