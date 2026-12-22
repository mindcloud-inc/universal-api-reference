# Doppler Marketing Automation: Get List

Retrieves a list from Doppler Marketing Automation.

```
POST https://connect.mindcloud.co/v2/universal/apps/dopplerMarketingAutomation/actions/get-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Doppler Marketing Automation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dopplerMarketingAutomation/actions/get-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "509702"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dopplerMarketingAutomation/actions/get-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "509702"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | Doppler list identifier. Example: `509702`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": [
        {}
      ],
      "creationDate": "2026-05-07T12:00:00.000Z",
      "currentStatus": "string",
      "listId": 1,
      "name": "Ava Chen",
      "subscribersCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links` | array<object> |  |
| `creationDate` | date |  |
| `currentStatus` | string |  |
| `listId` | number |  |
| `name` | string |  |
| `subscribersCount` | number |  |

## Native endpoint

Through the native Doppler Marketing Automation API, this operation is `GET /accounts/:accountName/lists/:listId` (base URL `https://restapi.fromdoppler.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-list.md) for the provider-specific parameters and requirements.

