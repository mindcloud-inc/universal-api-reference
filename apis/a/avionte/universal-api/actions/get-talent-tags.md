# Avionte: Get Talent Tags



```
POST https://connect.mindcloud.co/v2/universal/apps/avionte/actions/get-talent-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avionte `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avionte/actions/get-talent-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "talentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avionte/actions/get-talent-tags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "talentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `talentId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customFields": {},
      "resumeSkills": [
        {
          "id": 1,
          "name": "Ava Chen",
          "talentId": 1,
          "value": 1
        }
      ],
      "skills": [
        {
          "descriptionId": 1,
          "positionId": 1,
          "skillDescription": "string",
          "skillId": 1,
          "skillPosition": "string",
          "talentId": 1
        }
      ],
      "sources": [
        {
          "expirationDate": {},
          "id": 1,
          "sourceId": 1,
          "sourceName": "Ava Chen",
          "talentId": 1
        }
      ],
      "tags": [
        {
          "detail": "string",
          "detailId": 1,
          "expirationDate": {},
          "tag": "string",
          "tagId": 1,
          "talentId": 1,
          "talentTagId": 1
        }
      ],
      "talentId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customFields` | object |  |
| `resumeSkills[].id` | number |  |
| `resumeSkills[].name` | string |  |
| `resumeSkills[].talentId` | number |  |
| `resumeSkills[].value` | number |  |
| `skills[].descriptionId` | number |  |
| `skills[].positionId` | number |  |
| `skills[].skillDescription` | string |  |
| `skills[].skillId` | number |  |
| `skills[].skillPosition` | string |  |
| `skills[].talentId` | number |  |
| `sources[].expirationDate` | object |  |
| `sources[].id` | number |  |
| `sources[].sourceId` | number |  |
| `sources[].sourceName` | string |  |
| `sources[].talentId` | number |  |
| `tags[].detail` | string |  |
| `tags[].detailId` | number |  |
| `tags[].expirationDate` | object |  |
| `tags[].tag` | string |  |
| `tags[].tagId` | number |  |
| `tags[].talentId` | number |  |
| `tags[].talentTagId` | number |  |
| `talentId` | number |  |

## Native endpoint

Through the native Avionte API, this operation is `GET /front-office/v1/talent/:talentId/all-tags` (base URL `https://api.avionte.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-talent-tags.md) for the provider-specific parameters and requirements.

