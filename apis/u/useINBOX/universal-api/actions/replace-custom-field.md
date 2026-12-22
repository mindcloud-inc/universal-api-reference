# UseINBOX: Replace Custom Field

Replaces an existing custom field in UseINBOX.

```
POST https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/replace-custom-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UseINBOX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/replace-custom-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "Name": "Ava Chen",
    "Type": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/replace-custom-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "Name": "Ava Chen",
      "Type": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Custom field ID from INBOX. |
| `Name` | string | yes | Custom field name. |
| `Type` | number | yes | INBOX custom field type value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "Name": "Ava Chen",
      "Type": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `Name` | string |  |
| `Type` | number |  |

## Native endpoint

Through the native UseINBOX API, this operation is `PUT /inbox/v1/customfields/:id` (base URL `https://useapi.useinbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-custom-field.md) for the provider-specific parameters and requirements.

