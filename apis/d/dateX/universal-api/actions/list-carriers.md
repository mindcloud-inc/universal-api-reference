# DateX (Legacy): List Carriers



```
POST https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-carriers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DateX (Legacy) `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-carriers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dateX/actions/list-carriers/run', {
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
| `filters.carrierName` | string | no | Filter carriers by full carrier name. |
| `filters.carrierShortName` | string | no | Filter carriers by short name. |
| `filters.scac` | string | no | Filter carriers by SCAC code. |
| `filters.carrierId` | number | no | Filter carriers by numeric carrier ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrierId": 1,
      "createdOn": "string",
      "customFields": [
        {}
      ],
      "name": "Ava Chen",
      "scac": "string",
      "services": [
        {}
      ],
      "shortName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrierId` | number |  |
| `createdOn` | string |  |
| `customFields` | array<object> |  |
| `name` | string |  |
| `scac` | string |  |
| `services` | array<object> |  |
| `shortName` | string |  |

## Native endpoint

Through the native DateX (Legacy) API, this operation is `POST carriers/get` (base URL `https://{{credentials.environment}}.wavelength.host/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-carriers.md) for the provider-specific parameters and requirements.

