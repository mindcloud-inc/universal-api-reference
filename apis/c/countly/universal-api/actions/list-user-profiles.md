# Countly: List User Profiles

Retrieves all user profiles from Countly.

```
POST https://connect.mindcloud.co/v2/universal/apps/countly/actions/list-user-profiles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Countly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/countly/actions/list-user-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/countly/actions/list-user-profiles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Countly app ID to list user profiles for. |
| `iDisplayStart` | number | no | Offset from which to start displaying users. |
| `iDisplayLength` | number | no | Number of users to display from the offset. |
| `sSearch` | string | no | Full-word search on user names or email addresses. |
| `filter` | string | no | User filter, such as user-all, user-known, or user-anonymous. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | JSON string encoded MongoDB query for user filtering. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aaData": [
        {}
      ],
      "iTotalDisplayRecords": 1,
      "iTotalRecords": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aaData` | array<object> |  |
| `iTotalDisplayRecords` | number |  |
| `iTotalRecords` | number |  |

## Native endpoint

Through the native Countly API, this operation is `GET /o` (base URL `https://mindcloud-fe49f15890040.flex.countly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-profiles.md) for the provider-specific parameters and requirements.

