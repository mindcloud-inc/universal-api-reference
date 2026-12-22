# GetResponse: Get Campaign Statistics List Size

Retrieves list size statistics for GetResponse campaigns.

```
POST https://connect.mindcloud.co/v2/universal/apps/getResponse/actions/get-campaign-statistics-list-size/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GetResponse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/getResponse/actions/get-campaign-statistics-list-size/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/getResponse/actions/get-campaign-statistics-list-size/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | Campaign identifier for statistics lookup |
| `groupBy` | string | no | Group list-size statistics by interval |
| `createdOnFrom` | string | no | Start date for statistics window |
| `createdOnTo` | string | no | End date for statistics window |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedSubscribers": 1,
      "createdOn": "string",
      "removedSubscribers": 1,
      "totalSubscribers": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedSubscribers` | number |  |
| `createdOn` | string |  |
| `removedSubscribers` | number |  |
| `totalSubscribers` | number |  |

## Native endpoint

Through the native GetResponse API, this operation is `GET /campaigns/statistics/list-size` (base URL `https://api.getresponse.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-statistics-list-size.md) for the provider-specific parameters and requirements.

