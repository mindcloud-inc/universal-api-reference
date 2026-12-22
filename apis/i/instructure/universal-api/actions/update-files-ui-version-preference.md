# Instructure: Update Files UI Version Preference

Updates the Files UI version preference in Instructure Canvas.

```
POST https://connect.mindcloud.co/v2/universal/apps/instructure/actions/update-files-ui-version-preference/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instructure `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instructure/actions/update-files-ui-version-preference/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filesUiVersion": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instructure/actions/update-files-ui-version-preference/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filesUiVersion": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filesUiVersion` | string | yes | Preferred files UI version. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "files_ui_version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `files_ui_version` | string |  |

## Native endpoint

Through the native Instructure API, this operation is `PUT /users/self/files_ui_version_preference` (base URL `https://canvas.instructure.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-files-ui-version-preference.md) for the provider-specific parameters and requirements.

