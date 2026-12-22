# City of Tampa, Florida: List Police Events

Retrieves police events from City of Tampa, Florida.

```
POST https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/list-police-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a City of Tampa, Florida `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/list-police-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/list-police-events/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "alias": "string",
      "body": "string",
      "endDate": "string",
      "field_event_address": "string",
      "field_event_attachments": "string",
      "field_event_collection": "string",
      "field_event_collection_1": "string",
      "nid": "string",
      "startDate": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string |  |
| `body` | string |  |
| `endDate` | string |  |
| `field_event_address` | string |  |
| `field_event_attachments` | string |  |
| `field_event_collection` | string |  |
| `field_event_collection_1` | string |  |
| `nid` | string |  |
| `startDate` | string |  |
| `title` | string |  |

## Native endpoint

Through the native City of Tampa, Florida API, this operation is `GET /feeds/police-calendar-all` (base URL `https://www.tampa.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-police-events.md) for the provider-specific parameters and requirements.

