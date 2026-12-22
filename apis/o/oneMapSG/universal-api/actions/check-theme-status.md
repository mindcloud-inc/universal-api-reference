# OneMap SG: Check Theme Status

Retrieves the status of a OneMap SG theme.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/check-theme-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneMap SG `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/check-theme-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "queryName": "kindergartens",
    "dateTime": "2023-06-15T16:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/check-theme-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "queryName": "kindergartens",
      "dateTime": "2023-06-15T16:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `queryName` | string | yes | The theme query name. Example: `kindergartens`. |
| `dateTime` | string | yes | The date and time to check theme availability for. Example: `2023-06-15T16:00:00.000Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "UpdatedFile": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `UpdatedFile` | boolean |  |

## Native endpoint

Through the native OneMap SG API, this operation is `GET /api/public/themesvc/checkThemeStatus` (base URL `https://www.onemap.gov.sg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-theme-status.md) for the provider-specific parameters and requirements.

