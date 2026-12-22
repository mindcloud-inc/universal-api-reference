# Voiceflow: List Transcript Property Values

Retrieves transcript property values from Voiceflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/list-transcript-property-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voiceflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/list-transcript-property-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transcriptId": "69c5805ff9294436f0b75ee0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceflow/actions/list-transcript-property-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transcriptId": "69c5805ff9294436f0b75ee0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transcriptId` | string | yes | ID of the transcript to target. Example: `69c5805ff9294436f0b75ee0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "propertyValues": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "metadata": {},
          "propertyID": "string",
          "transcriptID": "string",
          "updatedAt": "2026-05-07T12:00:00.000Z",
          "value": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `propertyValues` | array<object> | Property values associated with the transcript. |
| `propertyValues[].createdAt` | date | When the property value was created. |
| `propertyValues[].metadata` | object | Optional metadata attached to the property value. |
| `propertyValues[].propertyID` | string | ID of the transcript property. |
| `propertyValues[].transcriptID` | string | ID of the transcript. |
| `propertyValues[].updatedAt` | date | When the property value was last updated. |
| `propertyValues[].value` | string | Stored property value. |

## Native endpoint

Through the native Voiceflow API, this operation is `GET https://analytics-api.voiceflow.com/v1/transcript-property-value/transcript/:transcriptId` (base URL `https://general-runtime.voiceflow.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transcript-property-values.md) for the provider-specific parameters and requirements.

