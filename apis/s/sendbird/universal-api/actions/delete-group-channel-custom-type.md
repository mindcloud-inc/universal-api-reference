# Sendbird: Delete Group Channel Custom Type



```
POST https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/delete-group-channel-custom-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendbird `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/delete-group-channel-custom-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/delete-group-channel-custom-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customType` | string | yes | The group channel custom type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customType` | string |  |

## Native endpoint

Through the native Sendbird API, this operation is `DELETE /group_channels/custom_types/:customType` (base URL `https://api-{{credentials.applicationId}}.sendbird.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-group-channel-custom-type.md) for the provider-specific parameters and requirements.

