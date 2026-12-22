# TalentHR: List Locations

Retrieves locations from TalentHR.

```
POST https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/list-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TalentHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/list-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/list-locations/run', {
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
      "fieldData": {},
      "id": 1,
      "name": "Ava Chen",
      "objectType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fieldData` | object | Additional location fields such as address and remote flag. |
| `id` | number | TalentHR location ID. |
| `name` | string | Location name. |
| `objectType` | string | Returned object type. |

## Native endpoint

Through the native TalentHR API, this operation is `GET /locations` (base URL `https://pubapi.talenthr.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-locations.md) for the provider-specific parameters and requirements.

