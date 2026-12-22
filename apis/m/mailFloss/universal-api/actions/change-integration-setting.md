# MailFloss: Change Integration Setting

Updates an integration setting in MailFloss.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailFloss/actions/change-integration-setting/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailFloss `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailFloss/actions/change-integration-setting/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailFloss/actions/change-integration-setting/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no | Integration setting ID. |
| `id` | string | yes | Integration ID to update. |
| `type` | string | yes | Setting type to modify. MailFloss documents whitelist, blacklist, aggressiveness, frequency, or action. |
| `data.keyword` | string | no | Keyword used for blacklist or whitelist insertion. |
| `data.processed` | boolean | no | Whether the job has finished processing. |
| `data.localpart` | boolean | no | Use the localpart for blacklist or whitelist insertion. |
| `data.domain` | boolean | no | Use the domain for blacklist or whitelist insertion. |
| `data.email` | boolean | no | Use the whole email address for blacklist or whitelist insertion. |
| `data.match` | string | no | Match type. MailFloss documents exact or contains. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string | Success status for the integration setting change. |

## Native endpoint

Through the native MailFloss API, this operation is `POST /settings/:id` (base URL `https://api.mailfloss.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/change-integration-setting.md) for the provider-specific parameters and requirements.

