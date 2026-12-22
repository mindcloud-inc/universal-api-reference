# Rosette Text Analytics: Compare Name Similarity



```
POST https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/compare-name-similarity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rosette Text Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/compare-name-similarity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name1.text": "Ava Chen",
    "name2.text": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/compare-name-similarity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name1.text": "Ava Chen",
      "name2.text": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name1.text` | string | yes | First name text to compare. |
| `name1.language` | string | no | Three-letter ISO 639-3 language code for the first name. |
| `name1.entityType` | string | no | Entity type such as PERSON, LOCATION, ORGANIZATION, or IDENTIFIER. Default: `PERSON`. |
| `name2.text` | string | yes | Second name text to compare. |
| `name2.language` | string | no | Three-letter ISO 639-3 language code for the second name. |
| `name2.entityType` | string | no | Entity type such as PERSON, LOCATION, ORGANIZATION, or IDENTIFIER. Default: `PERSON`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "score": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `score` | number |  |

## Native endpoint

Through the native Rosette Text Analytics API, this operation is `POST /name-similarity` (base URL `https://api.rosette.com/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compare-name-similarity.md) for the provider-specific parameters and requirements.

