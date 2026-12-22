# Clappia: Get Submission

Retrieves a submission record from Clappia.

```
POST https://connect.mindcloud.co/v2/universal/apps/clappia/actions/get-submission/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clappia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clappia/actions/get-submission/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "submissionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clappia/actions/get-submission/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string",
      "submissionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Clappia app ID. |
| `submissionId` | string | yes | Clappia submission ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "createdBy": {},
      "lastModifiedAt": 1,
      "lastModifiedBy": {},
      "owners": [
        {}
      ],
      "status": "string",
      "submissionFieldValues": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `createdBy` | object |  |
| `lastModifiedAt` | number |  |
| `lastModifiedBy` | object |  |
| `owners` | array<object> |  |
| `status` | string |  |
| `submissionFieldValues` | object |  |

## Native endpoint

Through the native Clappia API, this operation is `GET /submissions/getSubmission` (base URL `https://api-public-v4.clappia.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-submission.md) for the provider-specific parameters and requirements.

