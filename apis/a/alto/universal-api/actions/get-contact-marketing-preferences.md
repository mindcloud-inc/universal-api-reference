# Alto: Get Contact Marketing Preferences

Retrieves contact marketing preferences from Alto by contact ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-contact-marketing-preferences/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-contact-marketing-preferences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-contact-marketing-preferences/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | string | yes | Unique Alto contact identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionedBy": "string",
      "contactId": 1,
      "dateActioned": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "optInStatus": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionedBy` | string |  |
| `contactId` | number |  |
| `dateActioned` | date |  |
| `id` | number |  |
| `optInStatus` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Alto API, this operation is `GET /contacts/:contactId/preferences` (base URL `https://api.alto.zoopladev.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-marketing-preferences.md) for the provider-specific parameters and requirements.

