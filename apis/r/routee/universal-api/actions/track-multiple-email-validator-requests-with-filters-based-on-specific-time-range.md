# Routee: Track multiple Email Validator requests with filters based on specific time range

Tracks multiple email validator requests with filters based on specific time range in Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/track-multiple-email-validator-requests-with-filters-based-on-specific-time-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/track-multiple-email-validator-requests-with-filters-based-on-specific-time-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateStart": "string",
    "dateEnd": "string",
    "fieldName": "Ava Chen",
    "searchTerm": "string",
    "searchOperator": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/track-multiple-email-validator-requests-with-filters-based-on-specific-time-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateStart": "string",
      "dateEnd": "string",
      "fieldName": "Ava Chen",
      "searchTerm": "string",
      "searchOperator": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateStart` | string | yes | ISO-8601 date-time format. |
| `dateEnd` | string | yes | ISO-8601 date-time format. |
| `page` | string | no | The page number to retrieve, default value is 0 (meaning the first page). |
| `size` | string | no | The number of items to retrieve, default value is 20. Max value is 2000. |
| `fieldName` | string | yes | The name of the field to apply the filtering. Available values: email, exists, trackingId, hasValidFormat, hasValidDNS, label, |
| `searchTerm` | string | yes | The exact value that the specified field must match. |
| `searchOperator` | string | yes | The operator upon which the search operation will be executed. Possible values: 'IS', 'IS_NOT', 'CONTAINS', 'STARTS_WITH', 'ENDS_WITH'. |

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
| `content[].createdAt` | string |  |
| `content[].details` | object |  |
| `content[].details.exists` | boolean |  |
| `content[].details.hasValidDNS` | boolean |  |
| `content[].details.hasValidFormat` | boolean |  |
| `content[].email` | string |  |
| `content[].label` | string |  |
| `content[].price` | number |  |
| `content[].trackingId` | string |  |
| `first` | boolean |  |
| `last` | boolean |  |
| `number` | number |  |
| `numberOfElements` | number |  |
| `size` | number |  |
| `totalElements` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Routee API, this operation is `POST /emailvalidator/tracking` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/track-multiple-email-validator-requests-with-filters-based-on-specific-time-range.md) for the provider-specific parameters and requirements.

