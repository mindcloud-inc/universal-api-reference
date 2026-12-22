# SatisMeter: List Unsubscribed Emails



```
POST https://connect.mindcloud.co/v2/universal/apps/satisMeter/actions/list-unsubscribed-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SatisMeter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/satisMeter/actions/list-unsubscribed-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "61fce0adea447e24ec27d606"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/satisMeter/actions/list-unsubscribed-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "61fce0adea447e24ec27d606"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Project ID. Example: `61fce0adea447e24ec27d606`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "attributes": {
          "emails": [
            "ava@example.com"
          ]
        },
        "id": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Project unsubscribe resource. |
| `data.attributes` | object | Unsubscribe attributes. |
| `data.attributes.emails` | array<string> | Unsubscribed email addresses. |
| `data.id` | string | Project ID. |
| `data.type` | string | Resource type. |

## Native endpoint

Through the native SatisMeter API, this operation is `GET /api/v2/project-unsubscribes/:projectId` (base URL `https://app.satismeter.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-unsubscribed-emails.md) for the provider-specific parameters and requirements.

