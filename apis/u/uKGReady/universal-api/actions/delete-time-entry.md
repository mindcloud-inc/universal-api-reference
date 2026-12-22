# UKG Ready: Delete Time Entry



```
POST https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/delete-time-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UKG Ready `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/delete-time-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/delete-time-entry/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyID` | string | no |  |
| `time_entry_id` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "employee": {
        "accountId": 1
      },
      "endDate": "string",
      "startDate": "string",
      "timeEntries": [
        {
          "approvalStatus": "string",
          "calcTotal": 1,
          "costCenters": [
            {
              "index": 1,
              "value": {
                "id": 1
              }
            }
          ],
          "date": "string",
          "id": 1,
          "isCalc": true,
          "isRaw": true,
          "total": 1,
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `employee.accountId` | number |  |
| `endDate` | string |  |
| `startDate` | string |  |
| `timeEntries[].approvalStatus` | string |  |
| `timeEntries[].calcTotal` | number |  |
| `timeEntries[].costCenters[].index` | number |  |
| `timeEntries[].costCenters[].value.id` | number |  |
| `timeEntries[].date` | string |  |
| `timeEntries[].id` | number |  |
| `timeEntries[].isCalc` | boolean |  |
| `timeEntries[].isRaw` | boolean |  |
| `timeEntries[].total` | number |  |
| `timeEntries[].type` | string |  |

## Native endpoint

Through the native UKG Ready API, this operation is `DELETE /v2/companies/:cid/time-entries/:time_entry_id` (base URL `https://{{credentials.hostname}}/ta/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-time-entry.md) for the provider-specific parameters and requirements.

