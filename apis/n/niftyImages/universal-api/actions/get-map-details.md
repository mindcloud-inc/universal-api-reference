# NiftyImages: Get Map Details

Retrieves map details from NiftyImages.

```
POST https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/get-map-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NiftyImages `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/get-map-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/get-map-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | NiftyImages map URL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Clicks": 1,
      "CreateDate": "2026-05-07T12:00:00.000Z",
      "LastUpdated": "2026-05-07T12:00:00.000Z",
      "LocationsBad": 1,
      "LocationsGood": 1,
      "LocationsNotProcessed": 1,
      "Name": "Ava Chen",
      "Opens": 1,
      "Url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Clicks` | number |  |
| `CreateDate` | date |  |
| `LastUpdated` | date |  |
| `LocationsBad` | number |  |
| `LocationsGood` | number |  |
| `LocationsNotProcessed` | number |  |
| `Name` | string |  |
| `Opens` | number |  |
| `Url` | string |  |

## Native endpoint

Through the native NiftyImages API, this operation is `GET /Maps/Details` (base URL `https://api.niftyimages.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-map-details.md) for the provider-specific parameters and requirements.

