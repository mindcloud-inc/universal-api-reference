# condoo: List Custom Domains

Retrieves custom domains from condoo.

```
POST https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-custom-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a condoo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-custom-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-custom-domains/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `isEnabled` | boolean | no | Optional enabled-state selector. |
| `search` | string | no | Optional search string. |
| `searchBy` | string | no | Optional search field. Allowed value: host. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "custom_index_url": "https://example.com",
      "custom_not_found_url": "https://example.com",
      "date": "2026-05-07T12:00:00.000Z",
      "datetime": "2026-05-07T12:00:00.000Z",
      "host": "string",
      "id": 1,
      "is_enabled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `custom_index_url` | string |  |
| `custom_not_found_url` | string |  |
| `date` | date |  |
| `datetime` | date |  |
| `host` | string |  |
| `id` | number |  |
| `is_enabled` | boolean |  |

## Native endpoint

Through the native condoo API, this operation is `GET /domains/` (base URL `https://trk.condoo.systems/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-custom-domains.md) for the provider-specific parameters and requirements.

