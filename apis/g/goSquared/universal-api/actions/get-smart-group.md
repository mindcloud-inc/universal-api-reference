# GoSquared: Get Smart Group

Retrieves a smart group from GoSquared by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/get-smart-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoSquared `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/get-smart-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/get-smart-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | The identifier of the Smart Group to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filters": [
        {}
      ],
      "id": "string",
      "Links": [
        {}
      ],
      "name": "Ava Chen",
      "prefs": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filters` | array<object> | Provider filter rules that define the smart group. |
| `id` | string | GoSquared smart group identifier. |
| `Links` | array<object> | Provider link metadata returned for related smart group resources. |
| `name` | string | Display name of the smart group. |
| `prefs` | object | Provider preferences returned for the smart group. |

## Native endpoint

Through the native GoSquared API, this operation is `GET people/v1/smartgroups/:groupID` (base URL `https://api.gosquared.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-smart-group.md) for the provider-specific parameters and requirements.

