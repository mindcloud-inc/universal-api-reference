# Centers for Disease Control and Prevention: Get Media Embed Code

Retrieves media embed code from CDC Content Services.

```
POST https://connect.mindcloud.co/v2/universal/apps/centersForDiseaseControlAndPrevention/actions/get-media-embed-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Centers for Disease Control and Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centersForDiseaseControlAndPrevention/actions/get-media-embed-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centersForDiseaseControlAndPrevention/actions/get-media-embed-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mediaId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mediaId` | number | yes | The identifier of the media. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | string | HTML embed code returned by the CDC API. |

## Native endpoint

Through the native Centers for Disease Control and Prevention API, this operation is `GET /v2/resources/media/:mediaId/embed` (base URL `https://tools.cdc.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-media-embed-code.md) for the provider-specific parameters and requirements.

