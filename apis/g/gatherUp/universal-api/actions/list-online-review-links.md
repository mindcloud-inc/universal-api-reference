# GatherUp: List Online Review Links

Retrieves online review links from GatherUp.

```
POST https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/list-online-review-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GatherUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/list-online-review-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/list-online-review-links/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `businessId` | number | yes | Business id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "errorCode": 1,
      "errorMessage": "string",
      "OnlineReviewLinkShow": "https://example.com",
      "OnlineReviewLinkType": "https://example.com",
      "OnlineReviewLinkUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `errorCode` | number |  |
| `errorMessage` | string |  |
| `OnlineReviewLinkShow` | string |  |
| `OnlineReviewLinkType` | string |  |
| `OnlineReviewLinkUrl` | string |  |

## Native endpoint

Through the native GatherUp API, this operation is `POST /business/online-review-links/get` (base URL `https://app.gatherup.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-online-review-links.md) for the provider-specific parameters and requirements.

