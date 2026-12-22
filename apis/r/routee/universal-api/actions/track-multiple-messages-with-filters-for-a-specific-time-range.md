# Routee: Track multiple messages with filters for a specific time range

Tracks multiple messages with filters for a specific time range in Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/track-multiple-messages-with-filters-for-a-specific-time-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/track-multiple-messages-with-filters-for-a-specific-time-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateStart": "2026-05-07T12:00:00.000Z",
    "dateEnd": "2026-05-07T12:00:00.000Z",
    "fieldName": "Ava Chen",
    "searchTerm": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/track-multiple-messages-with-filters-for-a-specific-time-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateStart": "2026-05-07T12:00:00.000Z",
      "dateEnd": "2026-05-07T12:00:00.000Z",
      "fieldName": "Ava Chen",
      "searchTerm": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateStart` | date | yes | ISO-8601 date-time format (accept a date range only for the latest 7 days) |
| `dateEnd` | date | yes | ISO-8601 date-time format (accept a date range only for the latest 7 days) |
| `page` | number | no | The page number to retrieve, default value is 0 (meaning the first page). |
| `size` | number | no | The number of items to retrieve, default value is 20. Max value is 2000. |
| `sort` | string | no | The field name that will be used to sort the results. |
| `trackingId` | string | no | If provided then only the SMS messages for the specific Campaign Tracking Id will be retrieved. |
| `campaign` | boolean | no | If true it will return only SMS messages that belong to an SMS campaign. |
| `fieldName` | string | yes | The name of the field to filter. Available values: smsId, to, status.status, direction, label, campaign |
| `searchTerm` | string | yes | The exact value that the specified field must match. |
| `searchOperator` | string | no | Optional: The operator upon which the search operation will be executed. Possible values: 'is', 'is_not', 'contains', 'starts_with', 'ends_with'. If missing defaults to 'is'. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        [
          {}
        ]
      ],
      "first": true,
      "last": true,
      "number": 1,
      "numberOfElements": 1,
      "size": 1,
      "totalElements": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content[]` | array<object> |  |
| `content[].applicationName` | string |  |
| `content[].body` | string |  |
| `content[].campaignName` | string |  |
| `content[].country` | string |  |
| `content[].direction` | string |  |
| `content[].from` | string |  |
| `content[].groups[]` | array |  |
| `content[].latency` | number |  |
| `content[].messageId` | string |  |
| `content[].operator` | string |  |
| `content[].originatingService` | string |  |
| `content[].part` | number |  |
| `content[].parts` | number |  |
| `content[].price` | number |  |
| `content[].smsId` | string |  |
| `content[].status` | object |  |
| `content[].status.date` | string |  |
| `content[].status.reason` | object |  |
| `content[].status.reason.description` | string |  |
| `content[].status.reason.detailedStatus` | string |  |
| `content[].status.status` | string |  |
| `content[].to` | string |  |
| `first` | boolean |  |
| `last` | boolean |  |
| `number` | number |  |
| `numberOfElements` | number |  |
| `size` | number |  |
| `totalElements` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Routee API, this operation is `POST /sms/tracking` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/track-multiple-messages-with-filters-for-a-specific-time-range.md) for the provider-specific parameters and requirements.

