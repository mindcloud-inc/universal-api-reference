# Kintone: List Apps

Retrieves apps from Kintone.

```
POST https://connect.mindcloud.co/v2/universal/apps/kintone/actions/list-apps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kintone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kintone/actions/list-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kintone/actions/list-apps/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids` | list<number> | no | Filter by one or more Kintone app IDs. Accepts multiple values as an array. |
| `codes` | list<string> | no | Filter by one or more Kintone app codes. Accepts multiple values as an array. |
| `name` | string | no | Filter by app name prefix. |
| `spaceIds` | list<number> | no | Filter by one or more Kintone space IDs. Accepts multiple values as an array. |
| `limit` | number | no | Maximum number of apps to return. |
| `offset` | number | no | Number of apps to skip before returning results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apps": [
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
| `apps` | array<object> | List of apps visible to the current user. |

## Native endpoint

Through the native Kintone API, this operation is `GET /apps.json` (base URL `{{credentials.baseUrl}}/k/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-apps.md) for the provider-specific parameters and requirements.

