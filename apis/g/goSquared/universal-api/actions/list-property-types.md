# GoSquared: List Property Types

Retrieves person property types from GoSquared.

```
POST https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/list-property-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoSquared `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/list-property-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/list-property-types/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "manual": true,
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `manual` | boolean | Whether the property type was manually created. |
| `name` | string | Provider property name. |
| `type` | string | Provider property data type. |

## Native endpoint

Through the native GoSquared API, this operation is `GET people/v1/propertyTypes` (base URL `https://api.gosquared.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-property-types.md) for the provider-specific parameters and requirements.

