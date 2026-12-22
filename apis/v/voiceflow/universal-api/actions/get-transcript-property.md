# Voiceflow: Get Transcript Property

Retrieves a transcript property from Voiceflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/get-transcript-property/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voiceflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/get-transcript-property/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "propertyId": "trprop_123456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/get-transcript-property/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "propertyId": "trprop_123456"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `propertyId` | string | yes | ID of the property to target. Example: `trprop_123456`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "property": {
        "createdAt": "2026-05-07T12:00:00.000Z",
        "default": true,
        "id": "string",
        "name": "Ava Chen",
        "projectID": "string",
        "type": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `property.createdAt` | date | When the property was created. |
| `property.default` | boolean | Whether this is a default transcript property. |
| `property.id` | string | Transcript property ID. |
| `property.name` | string | Transcript property name. |
| `property.projectID` | string | Voiceflow project ID that owns the property. |
| `property.type` | string | Transcript property value type. |
| `property.updatedAt` | date | When the property was last updated. |

## Native endpoint

Through the native Voiceflow API, this operation is `GET https://analytics-api.voiceflow.com/v1/transcript-property/:propertyId` (base URL `https://general-runtime.voiceflow.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transcript-property.md) for the provider-specific parameters and requirements.

