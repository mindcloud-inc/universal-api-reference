# ActivityInfo: List Databases

Retrieves available databases from your ActivityInfo account.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/list-databases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/list-databases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/list-databases/run', {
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
      "billingAccountId": 1,
      "databaseId": "string",
      "description": "string",
      "label": "string",
      "languages": [
        "string"
      ],
      "ownerId": "string",
      "publishedTemplate": true,
      "suspended": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingAccountId` | number | Owning billing account ID. |
| `databaseId` | string | Globally unique database ID. |
| `description` | string | Database description. |
| `label` | string | Human-readable database name. |
| `languages` | array<string> | Configured language codes. |
| `ownerId` | string | Owner user ID. |
| `publishedTemplate` | boolean | Whether the database is published as a template. |
| `suspended` | boolean | Whether the database is suspended. |

## Native endpoint

Through the native ActivityInfo API, this operation is `GET /resources/databases` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-databases.md) for the provider-specific parameters and requirements.

