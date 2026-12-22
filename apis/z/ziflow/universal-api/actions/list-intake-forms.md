# Ziflow: List Intake Forms

Retrieves intake forms from your Ziflow account.

```
POST https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-intake-forms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ziflow `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-intake-forms/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-intake-forms/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "has_more": true,
      "intake_forms": [
        {
          "active": true,
          "id": "string",
          "name": "Ava Chen",
          "url": "https://example.com"
        }
      ],
      "page": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `has_more` | boolean |  |
| `intake_forms[].active` | boolean |  |
| `intake_forms[].id` | string |  |
| `intake_forms[].name` | string |  |
| `intake_forms[].url` | string |  |
| `page` | number |  |

## Native endpoint

Through the native Ziflow API, this operation is `GET /intake-forms` (base URL `https://api.ziflow.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-intake-forms.md) for the provider-specific parameters and requirements.

