# Sumo Logic: List Apps V2

Retrieves apps from the Sumo Logic App Catalog.

```
POST https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-apps-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumo Logic `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-apps-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-apps-v2/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no | Name of the app. |
| `author` | string | no | Author of the app. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountTypes": [
        "string"
      ],
      "attributes": "string",
      "author": "string",
      "beta": true,
      "description": "string",
      "icon": "string",
      "installable": true,
      "installs": 1,
      "latestVersion": "string",
      "modifiedAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "showOnMarketplace": true,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountTypes[]` | string |  |
| `attributes` | string |  |
| `author` | string |  |
| `beta` | boolean |  |
| `description` | string |  |
| `icon` | string |  |
| `installable` | boolean |  |
| `installs` | number |  |
| `latestVersion` | string |  |
| `modifiedAt` | date |  |
| `name` | string |  |
| `showOnMarketplace` | boolean |  |
| `uuid` | string |  |

## Native endpoint

Through the native Sumo Logic API, this operation is `GET /v2/apps` (base URL `https://api.sumologic.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-apps-v2.md) for the provider-specific parameters and requirements.

