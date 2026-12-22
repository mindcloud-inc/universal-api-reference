# ServiceTitan: Create Location



```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/create-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/create-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/create-location/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address.street` | string | no |  |
| `contacts[].type` | list<string> | no |  |
| `externalData.externalData[]` | array | no |  |
| `name` | string | no |  |
| `address` | object | no |  |
| `address.city` | string | no |  |
| `contacts[].value` | string | no |  |
| `externalData.applicationGuid` | string | no |  |
| `address.state` | string | no |  |
| `customerId` | number | no |  |
| `address.zip` | string | no |  |
| `externalData` | object | no |  |
| `address.country` | string | no |  |
| `contacts[]` | array | no |  |
| `address.unit` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ServiceTitan API returns.

## Native endpoint

Through the native ServiceTitan API, this operation is `POST crm/v2/tenant/{{credentials.tenant}}/locations` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-location.md) for the provider-specific parameters and requirements.

