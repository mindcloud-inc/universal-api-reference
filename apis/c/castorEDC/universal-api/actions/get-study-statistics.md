# Castor EDC: Get Study Statistics

Retrieves study statistics from Castor EDC by study ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/castorEDC/actions/get-study-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Castor EDC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/castorEDC/actions/get-study-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "study_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/castorEDC/actions/get-study-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "study_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `study_id` | string | yes | The ID of the study for which this call should be made |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {
        "self": {
          "href": "https://example.com"
        }
      },
      "records": {
        "institutes": [
          {
            "institute_id": "string",
            "institute_name": "Ava Chen",
            "record_count": 1
          }
        ],
        "total_count": 1
      },
      "study_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links.self.href` | string |  |
| `records.institutes[].institute_id` | string |  |
| `records.institutes[].institute_name` | string |  |
| `records.institutes[].record_count` | number |  |
| `records.total_count` | number |  |
| `study_id` | string |  |

## Native endpoint

Through the native Castor EDC API, this operation is `GET /study/:study_id/statistics` (base URL `https://us.castoredc.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-study-statistics.md) for the provider-specific parameters and requirements.

