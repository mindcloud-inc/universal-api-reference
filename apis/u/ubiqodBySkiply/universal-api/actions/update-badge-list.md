# Ubiqod by Skiply: Update Badge List



```
POST https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/update-badge-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ubiqod by Skiply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/update-badge-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "badgeListId": "string",
    "label": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/update-badge-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "badgeListId": "string",
      "label": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `badgeListId` | string | yes | Badge list ID. |
| `label` | string | yes | Updated badge list label. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "label": "string",
      "list": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Badge list ID. |
| `label` | string | Badge list label. |
| `list` | array<object> | Badges in the list. |

## Native endpoint

Through the native Ubiqod by Skiply API, this operation is `PATCH /badges/:badgeListId` (base URL `https://api.ubiqod.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-badge-list.md) for the provider-specific parameters and requirements.

