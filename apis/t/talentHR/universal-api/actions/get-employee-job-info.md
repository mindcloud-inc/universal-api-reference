# TalentHR: Get Employee Job Info

Retrieves employee job details from TalentHR.

```
POST https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/get-employee-job-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TalentHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/get-employee-job-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "employee": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/get-employee-job-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "employee": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `employee` | number | yes | TalentHR employee ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "benefits": [
        {}
      ],
      "compensationRecords": [
        {}
      ],
      "employmentStatuses": [
        {}
      ],
      "jobRecords": [
        {}
      ],
      "managerRecords": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `benefits` | array<object> |  |
| `compensationRecords` | array<object> |  |
| `employmentStatuses` | array<object> |  |
| `jobRecords` | array<object> |  |
| `managerRecords` | array<object> |  |

## Native endpoint

Through the native TalentHR API, this operation is `GET /employees/:employee/job` (base URL `https://pubapi.talenthr.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-employee-job-info.md) for the provider-specific parameters and requirements.

