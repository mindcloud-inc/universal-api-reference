# Sumsub: Import Applicant From Archive



```
POST https://connect.mindcloud.co/v2/universal/apps/sumsub/actions/import-applicant-from-archive/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumsub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumsub/actions/import-applicant-from-archive/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "archiveBase64": "UEsDB..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumsub/actions/import-applicant-from-archive/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "archiveBase64": "UEsDB..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `archiveBase64` | string | yes | Base64-encoded zip archive containing applicant.json and applicantIdDoc.json plus the associated image files. Example: `UEsDB...`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Sumsub API returns.

## Native endpoint

Through the native Sumsub API, this operation is `POST /resources/applicants/-/applicantImport` (base URL `https://api.sumsub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/import-applicant-from-archive.md) for the provider-specific parameters and requirements.

