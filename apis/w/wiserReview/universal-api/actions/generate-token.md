# WiserReview: Generate Token

Generates an auth token for WiserReview.

```
POST https://connect.mindcloud.co/v2/universal/apps/wiserReview/actions/generate-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WiserReview `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wiserReview/actions/generate-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dashboardApiKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wiserReview/actions/generate-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dashboardApiKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dashboardApiKey` | string | yes | API key from Settings in the WiserReview dashboard. |
| `expiresIn` | number | no | Optional number of days before the generated auth token expires. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authToken": "string",
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authToken` | string | Generated bearer auth token. |
| `message` | string | Provider status message. |
| `success` | boolean | Whether token generation succeeded. |

## Native endpoint

Through the native WiserReview API, this operation is `GET /authToken` (base URL `https://api.wiserreview.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-token.md) for the provider-specific parameters and requirements.

