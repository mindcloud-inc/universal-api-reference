# Kameleoon: Get all personalizations



```
POST https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-personalizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kameleoon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-personalizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paramsIo": "page=1, perPage=20"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-personalizations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paramsIo": "page=1, perPage=20"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paramsIo` | string | yes | Required query object documented by Kameleoon for list endpoints. Example: `page=1, perPage=20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributionWindow": 1,
      "category": "string",
      "collectingDataEnabled": true,
      "createdBy": 1,
      "customExpositionRate": 1,
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateEnded": "2026-05-07T12:00:00.000Z",
      "dateModified": "2026-05-07T12:00:00.000Z",
      "dateStarted": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "format": "string",
      "goals": [
        1
      ],
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributionWindow` | number |  |
| `category` | string |  |
| `collectingDataEnabled` | boolean |  |
| `createdBy` | number |  |
| `customExpositionRate` | number |  |
| `dateCreated` | date |  |
| `dateEnded` | date |  |
| `dateModified` | date |  |
| `dateStarted` | date |  |
| `description` | string |  |
| `format` | string |  |
| `goals` | array<number> |  |
| `id` | number |  |
| `name` | string |  |

## Native endpoint

Through the native Kameleoon API, this operation is `GET personalizations` (base URL `https://api.kameleoon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-personalizations.md) for the provider-specific parameters and requirements.

