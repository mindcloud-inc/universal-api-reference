# Showcase Workshop: Get Data

Retrieves a data item from Showcase Workshop.

```
POST https://connect.mindcloud.co/v2/universal/apps/showcaseWorkshop/actions/get-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Showcase Workshop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/showcaseWorkshop/actions/get-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/showcaseWorkshop/actions/get-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "guid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `guid` | string | yes | Unique GUID of the data item to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "dataName": "Ava Chen",
      "dataType": "string",
      "dateEntered": "2026-05-07T12:00:00.000Z",
      "dateInserted": "2026-05-07T12:00:00.000Z",
      "dateUpdated": "2026-05-07T12:00:00.000Z",
      "guid": "string",
      "showcaseId": 1,
      "showcaseName": "Ava Chen",
      "userEmail": "ava@example.com",
      "userFirstName": "Ava",
      "userId": 1,
      "userLastName": "Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string |  |
| `dataName` | string |  |
| `dataType` | string |  |
| `dateEntered` | date |  |
| `dateInserted` | date |  |
| `dateUpdated` | date |  |
| `guid` | string |  |
| `showcaseId` | number |  |
| `showcaseName` | string |  |
| `userEmail` | string |  |
| `userFirstName` | string |  |
| `userId` | number |  |
| `userLastName` | string |  |

## Native endpoint

Through the native Showcase Workshop API, this operation is `GET /data/{guid}` (base URL `https://app.showcaseworkshop.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data.md) for the provider-specific parameters and requirements.

