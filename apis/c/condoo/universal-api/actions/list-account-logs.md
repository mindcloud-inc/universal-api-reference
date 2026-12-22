# condoo: List Account Logs

Retrieves account logs from condoo.

```
POST https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-account-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a condoo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-account-logs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-account-logs/run', {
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
| `continentCode` | string | no | Optional continent code selector. |
| `countryCode` | string | no | Optional country code selector. |
| `deviceType` | string | no | Optional device type selector. |
| `search` | string | no | Optional search string. |
| `searchBy` | string | no | Optional search field. Allowed value: city_name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city_name": "Ava Chen",
      "continent_code": "string",
      "country_code": "string",
      "datetime": "2026-05-07T12:00:00.000Z",
      "device_type": "string",
      "ip": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city_name` | string |  |
| `continent_code` | string |  |
| `country_code` | string |  |
| `datetime` | date |  |
| `device_type` | string |  |
| `ip` | string |  |
| `type` | string |  |

## Native endpoint

Through the native condoo API, this operation is `GET /logs/` (base URL `https://trk.condoo.systems/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-account-logs.md) for the provider-specific parameters and requirements.

