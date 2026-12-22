# Doyle HCM: List company KYC document types

Retrieves company KYC document types from Doyle HCM.

```
POST https://connect.mindcloud.co/v2/universal/apps/doyleHCM/actions/list-company-kyc-document-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Doyle HCM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/doyleHCM/actions/list-company-kyc-document-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/doyleHCM/actions/list-company-kyc-document-types/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "fileTypes": "string",
      "isFile": true,
      "isRequired": true,
      "isSecondary": true,
      "key": "string",
      "name": "Ava Chen",
      "scope": 1,
      "trustLevel": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Document type description. |
| `fileTypes` | string | Accepted file type list when returned. |
| `isFile` | boolean | Whether the document type expects a file upload. |
| `isRequired` | boolean | Whether the document type is required. |
| `isSecondary` | boolean | Whether the document type is secondary. |
| `key` | string | Document type key. |
| `name` | string | Document type display name. |
| `scope` | number | Document scope code. |
| `trustLevel` | number | Trust level code for the document type. |

## Native endpoint

Through the native Doyle HCM API, this operation is `GET /wep/companies/:companyId/kyc/documenttypes` (base URL `https://api.worklio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-kyc-document-types.md) for the provider-specific parameters and requirements.

