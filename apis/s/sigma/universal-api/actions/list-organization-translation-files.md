# Sigma: List Organization Translation Files



```
POST https://connect.mindcloud.co/v2/universal/apps/sigma/actions/list-organization-translation-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sigma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sigma/actions/list-organization-translation-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sigma/actions/list-organization-translation-files/run', {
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
      "entries": [
        {}
      ],
      "hasMore": true,
      "nextPage": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entries` | array<object> | Organization translation file entries |
| `hasMore` | boolean | Deprecated pagination hint |
| `nextPage` | string | Cursor for the next page of translation files |
| `total` | number | Total number of translation files |

## Native endpoint

Through the native Sigma API, this operation is `GET /v2/translations/organization` (base URL `https://aws-api.sigmacomputing.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organization-translation-files.md) for the provider-specific parameters and requirements.

