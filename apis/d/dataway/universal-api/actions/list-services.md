# Dataway: List Services

Retrieves available services from Dataway for a selected category.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataway/actions/list-services/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dataway `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataway/actions/list-services/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataway/actions/list-services/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | Service category slug, for example airtime or data. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "billerIdentifierName": "Ava Chen",
        "name": "Ava Chen",
        "slug": "string",
        "status": "string",
        "variationLabel": "string"
      },
      "responseCode": "string",
      "responseDescription": "string",
      "responseMessage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | List of services for the selected category. |
| `data.billerIdentifierName` | string | Expected customer identifier label. |
| `data.name` | string | Service display name. |
| `data.slug` | string | Service slug. |
| `data.status` | string | Service status. |
| `data.variationLabel` | string | Label shown for variations. |
| `responseCode` | string | Provider response code. |
| `responseDescription` | string | Provider response description. |
| `responseMessage` | string | Provider response message. |

## Native endpoint

Through the native Dataway API, this operation is `GET /get-services` (base URL `https://datawayapp.com/vendor`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-services.md) for the provider-specific parameters and requirements.

