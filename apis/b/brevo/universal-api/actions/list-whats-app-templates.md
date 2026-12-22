# Brevo: List WhatsApp Templates



```
POST https://connect.mindcloud.co/v2/universal/apps/brevo/actions/list-whats-app-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brevo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brevo/actions/list-whats-app-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brevo/actions/list-whats-app-templates/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "templates": [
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
| `count` | number | The number of templates. |
| `templates` | array<object> | The WhatsApp templates. |

## Native endpoint

Through the native Brevo API, this operation is `GET /v3/whatsappCampaigns/template-list` (base URL `https://api.brevo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-whats-app-templates.md) for the provider-specific parameters and requirements.

