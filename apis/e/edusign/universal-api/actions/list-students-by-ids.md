# Edusign: List Students by IDs

Retrieves students from Edusign by ID list.

```
POST https://connect.mindcloud.co/v2/universal/apps/edusign/actions/list-students-by-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Edusign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edusign/actions/list-students-by-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "studentIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/edusign/actions/list-students-by-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "studentIds[]": ["string"],
      "studentIds[]": ["string"],
      "studentIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `studentIds[]` | array<string> | yes |  |
| `studentIds[]` | array<string> | yes |  |
| `studentIds[]` | array<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": [
        {
          "apiId": "string",
          "apiType": "string",
          "badgeId": "string",
          "company": "string",
          "dateCreated": "string",
          "dateUpdated": "string",
          "email": "ava@example.com",
          "fileNumber": "string",
          "firstname": "Ava",
          "groups": [
            "string"
          ],
          "hidden": 1,
          "id": "string",
          "language": "string",
          "lastname": "Chen",
          "multiAccountLoginCode": 1,
          "newPasswordNeeded": 1,
          "phone": "string",
          "photo": "string",
          "schoolId": "string",
          "signatureId": "string",
          "studentFollowerId": [
            "string"
          ],
          "tags": [
            "string"
          ],
          "trainingIds": [
            "string"
          ],
          "trainingName": "Ava Chen",
          "username": "Ava Chen",
          "variables": [
            "string"
          ]
        }
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | array<object> |  |
| `result[].apiId` | string |  |
| `result[].apiType` | string |  |
| `result[].badgeId` | string |  |
| `result[].company` | string |  |
| `result[].dateCreated` | string |  |
| `result[].dateUpdated` | string |  |
| `result[].email` | string |  |
| `result[].fileNumber` | string |  |
| `result[].firstname` | string |  |
| `result[].groups` | array<string> |  |
| `result[].hidden` | number |  |
| `result[].id` | string |  |
| `result[].language` | string |  |
| `result[].lastname` | string |  |
| `result[].multiAccountLoginCode` | number |  |
| `result[].newPasswordNeeded` | number |  |
| `result[].phone` | string |  |
| `result[].photo` | string |  |
| `result[].schoolId` | string |  |
| `result[].signatureId` | string |  |
| `result[].studentFollowerId` | array<string> |  |
| `result[].tags` | array<string> |  |
| `result[].trainingIds` | array<string> |  |
| `result[].trainingName` | string |  |
| `result[].username` | string |  |
| `result[].variables` | array<string> |  |
| `status` | string |  |

## Native endpoint

Through the native Edusign API, this operation is `POST /v1/student/by-ids` (base URL `https://ext.edusign.fr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-students-by-ids.md) for the provider-specific parameters and requirements.

