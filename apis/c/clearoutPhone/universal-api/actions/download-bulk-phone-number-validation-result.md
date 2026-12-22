# ClearoutPhone: Download Bulk Phone Number Validation Result

Retrieves the result of a bulk validation job from ClearoutPhone.

```
POST https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/download-bulk-phone-number-validation-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClearoutPhone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/download-bulk-phone-number-validation-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "5d076c8e3b53f9b0f3cf6abb"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/download-bulk-phone-number-validation-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "5d076c8e3b53f9b0f3cf6abb"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | Bulk validation list identifier Example: `5d076c8e3b53f9b0f3cf6abb`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `url` | string |  |

## Native endpoint

Through the native ClearoutPhone API, this operation is `POST /download/result` (base URL `https://api.clearoutphone.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-bulk-phone-number-validation-result.md) for the provider-specific parameters and requirements.

