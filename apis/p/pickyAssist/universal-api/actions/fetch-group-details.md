# Picky Assist: Fetch Group Details



```
POST https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/fetch-group-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Picky Assist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/fetch-group-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "group_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/fetch-group-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "group_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `group_id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "group_admins": [
        {
          "created_time": "string",
          "number": "string"
        }
      ],
      "group_created_date": "string",
      "group_icon_link": "https://example.com",
      "group_id": "string",
      "group_invite_link": "https://example.com",
      "group_members": [
        {
          "created_time": "string",
          "number": "string"
        }
      ],
      "group_subject": "string",
      "message": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `group_admins[].created_time` | string |  |
| `group_admins[].number` | string |  |
| `group_created_date` | string |  |
| `group_icon_link` | string |  |
| `group_id` | string |  |
| `group_invite_link` | string |  |
| `group_members[].created_time` | string |  |
| `group_members[].number` | string |  |
| `group_subject` | string |  |
| `message` | string |  |
| `status` | number |  |

## Native endpoint

Through the native Picky Assist API, this operation is `POST /group-details` (base URL `https://app.pickyassist.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-group-details.md) for the provider-specific parameters and requirements.

