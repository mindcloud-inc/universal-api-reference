# Xata: Get available extensions for image



```
POST https://connect.mindcloud.co/v2/universal/apps/xata/actions/list-extensions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xata `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xata/actions/list-extensions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationID": "string",
    "image": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xata/actions/list-extensions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationID": "string",
      "image": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationID` | string | yes | Unique identifier of the organization to check instance type availability for |
| `image` | string | yes | Image for which we list extensions |
| `region` | string | no | Region to list extensions for image in |

## Response

```json
{
  "success": true,
  "data": [
    {
      "extensions": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `extensions` | array<object> | Array of available images with their properties |

## Native endpoint

Through the native Xata API, this operation is `GET /organizations/:organizationID/extensions` (base URL `https://api.xata.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-extensions.md) for the provider-specific parameters and requirements.

