# MoreApp: Copy Form Version To Folder

Copies a form version to a folder in MoreApp.

```
POST https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/copy-form-version-to-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoreApp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/copy-form-version-to-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1,
    "formId": "string",
    "formVersionId": "string",
    "bodyCustomerId": 1,
    "folderId": "string",
    "formName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/copy-form-version-to-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1,
      "formId": "string",
      "formVersionId": "string",
      "bodyCustomerId": 1,
      "folderId": "string",
      "formName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes |  |
| `formId` | string | yes |  |
| `formVersionId` | string | yes |  |
| `brandingId` | string | no |  |
| `bodyCustomerId` | number | yes | Customer ID in the request body. |
| `folderId` | string | yes | Target folder ID for the copied form version. |
| `formName` | string | yes | Name for the copied form. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "folder": {},
      "form": {},
      "formVersion": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folder` | object | Target folder containing the copied form after the copy completes. |
| `form` | object | Copied form resource created by the operation. |
| `formVersion` | object | Draft form version created for the copied form. |

## Native endpoint

Through the native MoreApp API, this operation is `POST /api/v1.0/forms/customer/{{customerId}}/forms/{{formId}}/versions/{{formVersionId}}/copy` (base URL `https://api.moreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/copy-form-version-to-folder.md) for the provider-specific parameters and requirements.

