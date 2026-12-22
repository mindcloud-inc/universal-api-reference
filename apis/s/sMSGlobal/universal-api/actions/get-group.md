# SMSGlobal: Get Group

Retrieves a contact group from SMSGlobal by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/get-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSGlobal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/get-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/get-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The contact group identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactCount": 1,
      "defaultOrigin": "string",
      "id": 1,
      "isGlobal": true,
      "keyword": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactCount` | number | Number of contacts in the group. |
| `defaultOrigin` | string | Default SMS origin for the group. |
| `id` | number | Contact group identifier. |
| `isGlobal` | boolean | Whether the group is globally visible to sub accounts. |
| `keyword` | string | Email-to-SMS keyword for the group. |
| `name` | string | Group name. |

## Native endpoint

Through the native SMSGlobal API, this operation is `GET /v2/group/:id` (base URL `https://api.smsglobal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-group.md) for the provider-specific parameters and requirements.

