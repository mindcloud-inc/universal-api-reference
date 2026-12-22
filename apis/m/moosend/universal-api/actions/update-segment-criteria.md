# Moosend: Update Segment Criteria

Updates segment criteria in Moosend.

```
POST https://connect.mindcloud.co/v2/universal/apps/moosend/actions/update-segment-criteria/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moosend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moosend/actions/update-segment-criteria/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mailingListId": "string",
    "segmentId": "string",
    "criteriaId": "string",
    "field": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moosend/actions/update-segment-criteria/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mailingListId": "string",
      "segmentId": "string",
      "criteriaId": "string",
      "field": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mailingListId` | string | yes | The ID of the email list that contains the segment. |
| `segmentId` | string | yes | The ID of the segment. |
| `criteriaId` | string | yes | The ID of the criteria of a segment to be updated. |
| `field` | string | yes | The criterion used to filter the email list. See Field values . |
| `comparer` | string | no | The operator that defines how to compare a Field with its Value . See Comparer values. |
| `value` | string | no | The search term used to filter the specified Field . |
| `lastXMinutes` | number | no | Constrains the results by the time that has elapsed. |
| `dateFrom` | date | no | Constrains the results by a date span. |
| `dateTo` | date | no | Constrains the results by a date span. |
| `dateFunction` | string | no | The value used with custom fields of dateTime data type. See DateFunction values . |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Moosend API returns.

## Native endpoint

Through the native Moosend API, this operation is `POST /lists/{{MailingListID}}/segments/{{SegmentID}}/criteria/{{CriteriaID}}/update.json` (base URL `https://api.moosend.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-segment-criteria.md) for the provider-specific parameters and requirements.

