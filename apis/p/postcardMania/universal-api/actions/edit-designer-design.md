# PostcardMania: Edit Designer Design

Retrieves an edit session for a PostcardMania design.

```
POST https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/edit-designer-design/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PostcardMania `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/edit-designer-design/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "designID": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/edit-designer-design/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "designID": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `designID` | number | yes | Internal design identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "designID": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `designID` | number | Resolved design identifier for the editor session. |
| `url` | string | Designer editor URL for the requested design. |

## Native endpoint

Through the native PostcardMania API, this operation is `GET /design/{{designID}}/edit` (base URL `https://v3.pcmintegrations.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/edit-designer-design.md) for the provider-specific parameters and requirements.

