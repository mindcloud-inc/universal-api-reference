# Brevo: Get Contact Folder



```
POST https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-contact-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brevo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-contact-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "folderId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-contact-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "folderId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | number | yes | The contact folder identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Ava Chen",
      "totalBlacklisted": 1,
      "totalSubscribers": 1,
      "uniqueSubscribers": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | The folder id. |
| `name` | string | The folder name. |
| `totalBlacklisted` | number | The number of blacklisted contacts. |
| `totalSubscribers` | number | The number of subscribers. |
| `uniqueSubscribers` | number | The number of unique subscribers. |

## Native endpoint

Through the native Brevo API, this operation is `GET /v3/contacts/folders/:folderId` (base URL `https://api.brevo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-folder.md) for the provider-specific parameters and requirements.

