# condoo: Retrieve Website Statistics

Retrieves website statistics from condoo.

```
POST https://connect.mindcloud.co/v2/universal/apps/condoo/actions/retrieve-website-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a condoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/condoo/actions/retrieve-website-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endDate": "2026-05-07T12:00:00.000Z",
    "startDate": "2026-05-07T12:00:00.000Z",
    "websiteId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/condoo/actions/retrieve-website-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endDate": "2026-05-07T12:00:00.000Z",
      "startDate": "2026-05-07T12:00:00.000Z",
      "websiteId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `countryCode` | string | no | Optional country code. |
| `endDate` | date | yes | Required end date. |
| `startDate` | date | yes | Required start date. |
| `type` | string | no | Optional statistics type. |
| `utmSource` | string | no | Optional UTM source for supported UTM statistics types. |
| `websiteId` | number | yes | Required website ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bounces": 1,
      "pageviews": 1,
      "path": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounces` | number |  |
| `pageviews` | number |  |
| `path` | string |  |

## Native endpoint

Through the native condoo API, this operation is `GET /statistics/{website_id}` (base URL `https://trk.condoo.systems/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-website-statistics.md) for the provider-specific parameters and requirements.

