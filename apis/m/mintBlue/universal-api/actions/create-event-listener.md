# mintBlue: Create Event Listener

Creates a new event listener in mintBlue.

```
POST https://connect.mindcloud.co/v2/universal/apps/mintBlue/actions/create-event-listener/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a mintBlue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mintBlue/actions/create-event-listener/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params.name": "Ava Chen",
    "params.trigger.type": "string",
    "params.trigger.options": {},
    "params.actions[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mintBlue/actions/create-event-listener/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "params.name": "Ava Chen",
      "params.trigger.type": "string",
      "params.trigger.options": {},
      "params.actions[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params.name` | string | yes | Event listener name. |
| `params.trigger.type` | string | yes | Trigger type. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params.trigger.options` | object | yes | Trigger options object. For `mintblue.transaction.created`, include `project_id` and `txo`. |
| `params.actions[]` | array<object> | yes | Action definitions array. Use provider token `insert_into_project` (underscore) or `webhook`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actions": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "trigger": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actions` | array<object> |  |
| `id` | string |  |
| `name` | string |  |
| `trigger` | object |  |

## Native endpoint

Through the native mintBlue API, this operation is `POST /sdk/latest` (base URL `https://api.mintblue.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-event-listener.md) for the provider-specific parameters and requirements.

