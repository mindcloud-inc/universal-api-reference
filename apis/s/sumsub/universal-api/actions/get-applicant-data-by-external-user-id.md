# Sumsub: Get Applicant Data By External User ID



```
POST https://connect.mindcloud.co/v2/universal/apps/sumsub/actions/get-applicant-data-by-external-user-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumsub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumsub/actions/get-applicant-data-by-external-user-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "externalUserId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumsub/actions/get-applicant-data-by-external-user-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "externalUserId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `externalUserId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applicantPlatform": "string",
      "clientId": "string",
      "createdAt": "string",
      "createdBy": "string",
      "externalUserId": "string",
      "id": "string",
      "inspectionId": "string",
      "key": "string",
      "notes": [
        {
          "clientEntry": true,
          "createdAt": "string",
          "moderatorName": "Ava Chen",
          "note": "string"
        }
      ],
      "requiredIdDocs": {
        "docSets": [
          {
            "idDocSetType": "string",
            "types": [
              "string"
            ],
            "videoRequired": "string"
          }
        ]
      },
      "review": {
        "attemptCnt": 1,
        "attemptId": "string",
        "createDate": "string",
        "levelAutoCheckMode": {},
        "levelName": "Ava Chen",
        "priority": 1,
        "reviewId": "string",
        "reviewStatus": "string"
      },
      "tags": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicantPlatform` | string |  |
| `clientId` | string |  |
| `createdAt` | string |  |
| `createdBy` | string |  |
| `externalUserId` | string |  |
| `id` | string |  |
| `inspectionId` | string |  |
| `key` | string |  |
| `notes[].clientEntry` | boolean |  |
| `notes[].createdAt` | string |  |
| `notes[].moderatorName` | string |  |
| `notes[].note` | string |  |
| `requiredIdDocs.docSets[].idDocSetType` | string |  |
| `requiredIdDocs.docSets[].types[]` | string |  |
| `requiredIdDocs.docSets[].videoRequired` | string |  |
| `review.attemptCnt` | number |  |
| `review.attemptId` | string |  |
| `review.createDate` | string |  |
| `review.levelAutoCheckMode` | object |  |
| `review.levelName` | string |  |
| `review.priority` | number |  |
| `review.reviewId` | string |  |
| `review.reviewStatus` | string |  |
| `tags[]` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Sumsub API, this operation is `GET /resources/applicants/-;externalUserId=:externalUserId/one` (base URL `https://api.sumsub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-applicant-data-by-external-user-id.md) for the provider-specific parameters and requirements.

