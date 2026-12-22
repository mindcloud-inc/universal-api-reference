# ChurchStamp: Get a Campaign

Retrieves campaign details from ChurchStamp by campaign ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-a-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChurchStamp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-a-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "1731535111267x707091876624990200"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-a-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "1731535111267x707091876624990200"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | Unique identifier for the campaign. Example: `1731535111267x707091876624990200`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "Address": "string",
      "Design_id": "string",
      "Name": "Ava Chen",
      "Return URL": "https://example.com",
      "User": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `Address` | string |  |
| `Design_id` | string |  |
| `Name` | string |  |
| `Return URL` | string |  |
| `User` | string |  |

## Native endpoint

Through the native ChurchStamp API, this operation is `GET /get-a-campaigns` (base URL `https://v2.churchstamp.com/api/1.1/wf`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-campaign.md) for the provider-specific parameters and requirements.

