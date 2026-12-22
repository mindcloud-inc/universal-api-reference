# Zoho ZeptoMail: List Suppressions

Retrieves suppression list entries from Zoho ZeptoMail.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoZeptoMail/actions/list-suppressions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho ZeptoMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoZeptoMail/actions/list-suppressions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoZeptoMail/actions/list-suppressions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `type` | string | yes | Suppression category to manage. |
| `mailagent_keys[0]` | string | no | Filter suppression entries by agent alias. |
| `limit` | number | no | Maximum number of suppression entries to return. |
| `offset` | number | no | Number of suppression entries to skip before returning results. |
| `dateFrom` | string | no | Fetch entries modified on or after this date and time. |
| `dateTo` | string | no | Fetch entries modified on or before this date and time. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "action": "string",
          "description": "string",
          "mailagent_key": "string",
          "modified_time": "2026-05-07T12:00:00.000Z",
          "status": "string",
          "value": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].action` | string |  |
| `data[].description` | string |  |
| `data[].mailagent_key` | string |  |
| `data[].modified_time` | date |  |
| `data[].status` | string |  |
| `data[].value` | string |  |

## Native endpoint

Through the native Zoho ZeptoMail API, this operation is `GET suppressions/:type` (base URL `https://api.zeptomail.com/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-suppressions.md) for the provider-specific parameters and requirements.

