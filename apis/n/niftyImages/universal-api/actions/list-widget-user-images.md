# NiftyImages: List Widget User Images

Retrieves widget user images from NiftyImages.

```
POST https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/list-widget-user-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NiftyImages `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/list-widget-user-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "widgetKey": "string",
    "user": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/list-widget-user-images/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "widgetKey": "string",
      "user": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `widgetKey` | string | yes | Widget key. |
| `user` | string | yes | User identifier. |
| `startDate` | string | no | Start date in ISO 8601 format. |
| `endDate` | string | no | End date in ISO 8601 format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ImageID": 1,
      "ImageType": "string",
      "Impressions": 1,
      "Name": "Ava Chen",
      "Suspended": true,
      "Uri": "string",
      "User": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ImageID` | number |  |
| `ImageType` | string |  |
| `Impressions` | number |  |
| `Name` | string |  |
| `Suspended` | boolean |  |
| `Uri` | string |  |
| `User` | string |  |

## Native endpoint

Through the native NiftyImages API, this operation is `GET /Widgets/:widgetKey/Images/:user` (base URL `https://api.niftyimages.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-widget-user-images.md) for the provider-specific parameters and requirements.

