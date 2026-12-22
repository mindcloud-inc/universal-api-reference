# Hygraph: Introspect Schema

Retrieves GraphQL schema details from Hygraph.

```
POST https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/introspect-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hygraph `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/introspect-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hygraph/actions/introspect-schema/run', {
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
      "data": {
        "__schema": {
          "mutationType": {},
          "queryType": {},
          "types": [
            {}
          ]
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.__schema` | object | Hygraph GraphQL schema introspection object. |
| `data.__schema.mutationType` | object | Schema mutation root type. |
| `data.__schema.queryType` | object | Schema query root type. |
| `data.__schema.types` | array<object> | GraphQL schema types. |

## Native endpoint

Through the native Hygraph API, this operation is `POST` (base URL `{{credentials.endpoint}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/introspect-schema.md) for the provider-specific parameters and requirements.

