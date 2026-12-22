# Podio: List Apps by Space

Retrieves apps in a Podio space.

```
POST https://connect.mindcloud.co/v2/universal/apps/podio/actions/list-apps-by-space/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podio/actions/list-apps-by-space/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": "123456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podio/actions/list-apps-by-space/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceId": "123456"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `spaceId` | number | yes | The space ID. Example: `123456`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeInactive` | boolean | no | True if inactive apps should be included. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": 1,
      "config": {},
      "currentRevision": 1,
      "defaultViewId": 1,
      "isDefault": true,
      "itemAccountingInfo": {},
      "link": "https://example.com",
      "linkAdd": "https://example.com",
      "original": 1,
      "sharefileVaultUrl": "https://example.com",
      "spaceId": 1,
      "status": "string",
      "url": "https://example.com",
      "urlAdd": "https://example.com",
      "urlLabel": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appId` | number |  |
| `config` | object |  |
| `currentRevision` | number |  |
| `defaultViewId` | number |  |
| `isDefault` | boolean |  |
| `itemAccountingInfo` | object |  |
| `link` | string |  |
| `linkAdd` | string |  |
| `original` | number |  |
| `sharefileVaultUrl` | string |  |
| `spaceId` | number |  |
| `status` | string |  |
| `url` | string |  |
| `urlAdd` | string |  |
| `urlLabel` | string |  |

## Native endpoint

Through the native Podio API, this operation is `GET /app/space/:space_id/` (base URL `https://api.podio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-apps-by-space.md) for the provider-specific parameters and requirements.

