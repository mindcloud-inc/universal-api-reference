# Smartcat: Get Document Statistics

Retrieves document statistics from the Smartcat account.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-document-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smartcat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-document-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "abc_9"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-document-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "abc_9"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | string | yes | Document ID in the format documentId_targetLanguageId Example: `abc_9`. |
| `onlyExactMatches` | boolean | no | Whether to count only exact translation memory matches Example: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "changeStamp": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "documentId": "string",
      "externalTag": "string",
      "isConfirmedByPretranslate": true,
      "jobId": "string",
      "language": "string",
      "projectId": "string",
      "stageType": "string",
      "userId": "string",
      "vendorAccountId": "string",
      "wordcounts": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string | The account in which the project was created |
| `changeStamp` | string | Change stamp |
| `date` | date | The date for which statistics were collected |
| `documentId` | string | Document ID |
| `externalTag` | string | External system tag |
| `isConfirmedByPretranslate` | boolean | Whether the statistics reflect pretranslated confirmations |
| `jobId` | string | Job ID when applicable |
| `language` | string | Target language |
| `projectId` | string | Project ID |
| `stageType` | string | Workflow stage type |
| `userId` | string | User ID |
| `vendorAccountId` | string | Vendor account ID when applicable |
| `wordcounts` | object | Word count model for segment confirmation statistics |

## Native endpoint

Through the native Smartcat API, this operation is `GET /api/integration/v1/document/statistics` (base URL `https://smartcat.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document-statistics.md) for the provider-specific parameters and requirements.

