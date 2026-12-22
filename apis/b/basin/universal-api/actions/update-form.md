# Basin: Update Form

Updates an existing form in Basin.

```
POST https://connect.mindcloud.co/v2/universal/apps/basin/actions/update-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Basin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/basin/actions/update-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/basin/actions/update-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | ID of the form to update. |
| `form` | object | no | Form fields to update. |
| `form.name` | string | no | New form name. |
| `form.project_id` | number | no | Project that owns the form. |
| `form.timezone` | string | no | Form timezone. |
| `form.redirect_url` | string | no | Redirect URL after submission. |
| `form.notification_emails` | string | no | Notification recipient emails. |
| `form.autoreply` | boolean | no | Whether autoreply is enabled. |
| `form.autoreply_body` | string | no | Autoresponse email body. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Basin API returns.

## Native endpoint

Through the native Basin API, this operation is `PUT /api/v1/forms/:id` (base URL `https://usebasin.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-form.md) for the provider-specific parameters and requirements.

