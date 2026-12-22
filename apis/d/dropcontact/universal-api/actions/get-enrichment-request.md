# Dropcontact: Get Enrichment Request

Retrieves contact enrichment results from Dropcontact.

```
POST https://connect.mindcloud.co/v2/universal/apps/dropcontact/actions/get-enrichment-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dropcontact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropcontact/actions/get-enrichment-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dropcontact/actions/get-enrichment-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `forceResults` | boolean | no | Return partial results even if processing is still running. |
| `requestId` | string | yes | Request ID returned by the enrich POST call. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credits_left": 1,
      "data": [
        {}
      ],
      "error": true,
      "status": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits_left` | number |  |
| `data` | array<object> |  |
| `error` | boolean |  |
| `status` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Dropcontact API, this operation is `GET /v1/enrich/all/{{requestId}}` (base URL `https://api.dropcontact.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-enrichment-request.md) for the provider-specific parameters and requirements.

