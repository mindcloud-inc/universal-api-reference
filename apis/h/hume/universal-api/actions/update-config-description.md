# Hume: Update config description



```
POST https://connect.mindcloud.co/v2/universal/apps/hume/actions/update-config-description/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hume `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hume/actions/update-config-description/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "version": 1,
    "versionDescription": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hume/actions/update-config-description/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "version": 1,
      "versionDescription": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | EVI config identifier. |
| `version` | number | yes | Version number. |
| `versionDescription` | string | yes | Updated config version description. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": 1,
      "eviVersion": "string",
      "id": "string",
      "modifiedOn": 1,
      "name": "Ava Chen",
      "prompt": {},
      "tools": [
        [
          {}
        ]
      ],
      "version": 1,
      "versionDescription": "string",
      "voice": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | number |  |
| `eviVersion` | string |  |
| `id` | string |  |
| `modifiedOn` | number |  |
| `name` | string |  |
| `prompt` | object |  |
| `tools[]` | array<object> |  |
| `version` | number |  |
| `versionDescription` | string |  |
| `voice` | object |  |

## Native endpoint

Through the native Hume API, this operation is `PATCH /v0/evi/configs/:id/version/:version` (base URL `https://api.hume.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-config-description.md) for the provider-specific parameters and requirements.

