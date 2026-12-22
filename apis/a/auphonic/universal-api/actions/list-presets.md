# Auphonic: List Presets

Retrieves presets from Auphonic.

```
POST https://connect.mindcloud.co/v2/universal/apps/auphonic/actions/list-presets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Auphonic `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/auphonic/actions/list-presets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/auphonic/actions/list-presets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `presetType` | list<string> | no | Choose which preset set to return. One of: `all_presets`, `auphonic_presets`, `personal_presets`. |
| `minimalData` | boolean | no | Return only minimal preset data. |
| `uuidsOnly` | boolean | no | Return only preset UUIDs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creationTime": "2026-05-07T12:00:00.000Z",
      "isMultitrack": true,
      "metadata": {
        "title": "string"
      },
      "presetName": "Ava Chen",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationTime` | date |  |
| `isMultitrack` | boolean |  |
| `metadata.title` | string |  |
| `presetName` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Auphonic API, this operation is `GET /presets.json` (base URL `https://auphonic.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-presets.md) for the provider-specific parameters and requirements.

