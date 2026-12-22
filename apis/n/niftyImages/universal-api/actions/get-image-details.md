# NiftyImages: Get Image Details

Retrieves image details from NiftyImages.

```
POST https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/get-image-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NiftyImages `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/get-image-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/get-image-details/run', {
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
| `url` | string | yes | NiftyImages image URL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CreateDate": "2026-05-07T12:00:00.000Z",
      "ImageType": "string",
      "LastUpdated": "2026-05-07T12:00:00.000Z",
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
| `CreateDate` | date |  |
| `ImageType` | string |  |
| `LastUpdated` | date |  |
| `Name` | string |  |
| `Opens` | number |  |
| `Url` | string |  |

## Native endpoint

Through the native NiftyImages API, this operation is `GET /Image` (base URL `https://api.niftyimages.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-image-details.md) for the provider-specific parameters and requirements.

