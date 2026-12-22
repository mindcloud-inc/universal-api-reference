# Deputy: List Countries

Retrieves the country list from Deputy.

```
POST https://connect.mindcloud.co/v2/universal/apps/deputy/actions/list-countries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deputy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deputy/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deputy/actions/list-countries/run', {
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
      "_DPMetaData": {},
      "Active": true,
      "Code": "string",
      "CodeA3": "string",
      "Country": "string",
      "Created": "2026-05-07T12:00:00.000Z",
      "Id": 1,
      "Modified": "2026-05-07T12:00:00.000Z",
      "Region": "string",
      "SortOrder": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_DPMetaData` | object |  |
| `Active` | boolean |  |
| `Code` | string |  |
| `CodeA3` | string |  |
| `Country` | string |  |
| `Created` | date |  |
| `Id` | number |  |
| `Modified` | date |  |
| `Region` | string |  |
| `SortOrder` | number |  |

## Native endpoint

Through the native Deputy API, this operation is `POST /api/v1/resource/Country/QUERY` (base URL `https://{{credentials.endpoint}}.deputy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-countries.md) for the provider-specific parameters and requirements.

