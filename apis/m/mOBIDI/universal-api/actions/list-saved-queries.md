# MOBIDI: List Saved Queries

Retrieves saved user queries from MOBIDI.

```
POST https://connect.mindcloud.co/v2/universal/apps/mOBIDI/actions/list-saved-queries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MOBIDI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mOBIDI/actions/list-saved-queries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mOBIDI/actions/list-saved-queries/run', {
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
      "IdSavedMobidiQuery": "string",
      "MobidiQuery": {},
      "QueryName": "Ava Chen",
      "UserEmail": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `IdSavedMobidiQuery` | string | Saved query identifier. |
| `MobidiQuery` | object | Saved MobidiQuery payload. |
| `QueryName` | string | Saved query name. |
| `UserEmail` | string | Email address that owns the saved query. |

## Native endpoint

Through the native MOBIDI API, this operation is `POST /MobidiQueryManagerHandler` (base URL `https://servis2.dece.com.tr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-saved-queries.md) for the provider-specific parameters and requirements.

