# Curator: Delete Ad

Deletes an existing ad or custom post from Curator.

```
POST https://connect.mindcloud.co/v2/universal/apps/curator/actions/delete-ad/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Curator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/curator/actions/delete-ad/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "adId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/curator/actions/delete-ad/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "adId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `adId` | string | yes | ID of the ad to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": true,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | boolean |  |
| `success` | boolean |  |

## Native endpoint

Through the native Curator API, this operation is `DELETE /v1.2/ads/:AD_ID` (base URL `https://api.curator.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-ad.md) for the provider-specific parameters and requirements.

