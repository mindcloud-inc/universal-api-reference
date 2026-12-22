# Zoho ZeptoMail: Get Template

Retrieves an email template from Zoho ZeptoMail.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoZeptoMail/actions/get-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho ZeptoMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoZeptoMail/actions/get-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoZeptoMail/actions/get-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateKey` | string | yes | Template key to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "created_time": "2026-05-07T12:00:00.000Z",
        "description": "string",
        "modified_time": "2026-05-07T12:00:00.000Z",
        "subject": "string",
        "template_alias": "string",
        "template_key": "string",
        "template_name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.created_time` | date |  |
| `data.description` | string |  |
| `data.modified_time` | date |  |
| `data.subject` | string |  |
| `data.template_alias` | string |  |
| `data.template_key` | string |  |
| `data.template_name` | string |  |

## Native endpoint

Through the native Zoho ZeptoMail API, this operation is `GET agents/:agentAlias/templates/:templateKey` (base URL `https://api.zeptomail.com/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template.md) for the provider-specific parameters and requirements.

