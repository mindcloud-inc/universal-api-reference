# Affinda: Get specific extractor

Retrieves a specific extractor from Affinda.

```
POST https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-extractor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Affinda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-extractor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-extractor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | Extractor's identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseExtractor": {},
      "category": "string",
      "createdDt": "2026-05-07T12:00:00.000Z",
      "fieldGroups": [
        {}
      ],
      "identifier": "string",
      "isCustom": true,
      "lastTrainedDt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "namePlural": "Ava Chen",
      "organization": {},
      "validatable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseExtractor` | object |  |
| `category` | string |  |
| `createdDt` | date |  |
| `fieldGroups` | array<object> |  |
| `identifier` | string |  |
| `isCustom` | boolean |  |
| `lastTrainedDt` | date |  |
| `name` | string |  |
| `namePlural` | string |  |
| `organization` | object |  |
| `validatable` | boolean |  |

## Native endpoint

Through the native Affinda API, this operation is `GET /v3/extractors/:identifier` (base URL `https://api.us1.affinda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-extractor.md) for the provider-specific parameters and requirements.

