# Edusign: List Professors

Retrieves professors from Edusign.

```
POST https://connect.mindcloud.co/v2/universal/apps/edusign/actions/list-professors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Edusign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edusign/actions/list-professors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "page": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/edusign/actions/list-professors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "page": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | string | yes | Query param for pagination, starts at page "0" and displays 100 professors per page |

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
          "dateCreated": "string",
          "dateUpdated": "string",
          "email": "ava@example.com",
          "firstname": "Ava",
          "hidden": [
            "string"
          ],
          "id": "string",
          "index": 1,
          "lastname": "Chen",
          "loginCode": [
            "string"
          ],
          "magicLinkToken": "https://example.com",
          "multiAccountLoginCode": "string",
          "newPasswordToken": "string",
          "oldApiId": "string",
          "oldApiType": "string",
          "oldHidden": "string",
          "password": "string",
          "phone": "string",
          "pin": "string",
          "professorId": "string",
          "schoolDateCreated": "string",
          "schoolDateUpdated": "string",
          "schoolId": [
            "string"
          ],
          "speciality": "string",
          "tags": [
            "string"
          ],
          "teamsForThisSchool": true,
          "teamsId": [
            "string"
          ],
          "zoomForThisSchool": true,
          "zoomId": [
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
| `result[].dateCreated` | string |  |
| `result[].dateUpdated` | string |  |
| `result[].email` | string |  |
| `result[].firstname` | string |  |
| `result[].hidden` | array<string> |  |
| `result[].id` | string |  |
| `result[].index` | number |  |
| `result[].lastname` | string |  |
| `result[].loginCode` | array<string> |  |
| `result[].magicLinkToken` | string |  |
| `result[].multiAccountLoginCode` | string |  |
| `result[].newPasswordToken` | string |  |
| `result[].oldApiId` | string |  |
| `result[].oldApiType` | string |  |
| `result[].oldHidden` | string |  |
| `result[].password` | string |  |
| `result[].phone` | string |  |
| `result[].pin` | string |  |
| `result[].professorId` | string |  |
| `result[].schoolDateCreated` | string |  |
| `result[].schoolDateUpdated` | string |  |
| `result[].schoolId` | array<string> |  |
| `result[].speciality` | string |  |
| `result[].tags` | array<string> |  |
| `result[].teamsForThisSchool` | boolean |  |
| `result[].teamsId` | array<string> |  |
| `result[].zoomForThisSchool` | boolean |  |
| `result[].zoomId` | array<string> |  |
| `status` | string |  |

## Native endpoint

Through the native Edusign API, this operation is `GET /v1/professor` (base URL `https://ext.edusign.fr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-professors.md) for the provider-specific parameters and requirements.

