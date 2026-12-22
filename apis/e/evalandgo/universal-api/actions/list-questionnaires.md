# Evalandgo: List Questionnaires

Retrieves questionnaires from Evalandgo.

```
POST https://connect.mindcloud.co/v2/universal/apps/evalandgo/actions/list-questionnaires/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evalandgo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evalandgo/actions/list-questionnaires/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evalandgo/actions/list-questionnaires/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no |  |
| `active` | boolean | no |  |
| `blocked` | boolean | no |  |
| `visible` | boolean | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderCreateAt` | string | no |  |
| `orderId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@context": "string",
      "@id": "string",
      "@type": "string",
      "hydra:member": [
        {
          "@id": "string",
          "@type": "string",
          "active": true,
          "createAt": "string",
          "endDateTime": {},
          "id": 1,
          "label": {},
          "name": "Ava Chen",
          "nonStartedRespondentsCount": 1,
          "numberRespondent": 1,
          "questionnaireUrl": {},
          "questions": [
            {
              "@id": "string",
              "@type": "string",
              "id": 1,
              "label": "string",
              "position": 1
            }
          ],
          "startDateTime": {},
          "updatedAt": "string"
        }
      ],
      "hydra:search": {
        "@type": "string",
        "hydra:mapping": [
          {
            "@type": "string",
            "property": "string",
            "required": true,
            "variable": "string"
          }
        ],
        "hydra:template": "string",
        "hydra:variableRepresentation": "string"
      },
      "hydra:totalItems": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@context` | string |  |
| `@id` | string |  |
| `@type` | string |  |
| `hydra:member[].@id` | string |  |
| `hydra:member[].@type` | string |  |
| `hydra:member[].active` | boolean |  |
| `hydra:member[].createAt` | string |  |
| `hydra:member[].endDateTime` | object |  |
| `hydra:member[].id` | number |  |
| `hydra:member[].label` | object |  |
| `hydra:member[].name` | string |  |
| `hydra:member[].nonStartedRespondentsCount` | number |  |
| `hydra:member[].numberRespondent` | number |  |
| `hydra:member[].questionnaireUrl` | object |  |
| `hydra:member[].questions[].@id` | string |  |
| `hydra:member[].questions[].@type` | string |  |
| `hydra:member[].questions[].id` | number |  |
| `hydra:member[].questions[].label` | string |  |
| `hydra:member[].questions[].position` | number |  |
| `hydra:member[].startDateTime` | object |  |
| `hydra:member[].updatedAt` | string |  |
| `hydra:search.@type` | string |  |
| `hydra:search.hydra:mapping[].@type` | string |  |
| `hydra:search.hydra:mapping[].property` | string |  |
| `hydra:search.hydra:mapping[].required` | boolean |  |
| `hydra:search.hydra:mapping[].variable` | string |  |
| `hydra:search.hydra:template` | string |  |
| `hydra:search.hydra:variableRepresentation` | string |  |
| `hydra:totalItems` | number |  |

## Native endpoint

Through the native Evalandgo API, this operation is `GET /api/v3/questionnaires` (base URL `https://app.evalandgo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-questionnaires.md) for the provider-specific parameters and requirements.

