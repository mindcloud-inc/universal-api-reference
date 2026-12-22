# Jaicob: Retrieve Candidate



```
POST https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/retrieve-candidate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jaicob `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/retrieve-candidate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/retrieve-candidate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Candidate identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applicantDetails": {},
      "certifications": [
        {}
      ],
      "description": "string",
      "educations": [
        {}
      ],
      "function": "string",
      "id": "string",
      "languages": [
        {}
      ],
      "skills": [
        {}
      ],
      "status": "string",
      "tags": [
        "string"
      ],
      "workExperiences": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicantDetails` | object |  |
| `certifications` | array<object> |  |
| `description` | string |  |
| `educations` | array<object> |  |
| `function` | string |  |
| `id` | string |  |
| `languages` | array<object> |  |
| `skills` | array<object> |  |
| `status` | string |  |
| `tags` | array<string> |  |
| `workExperiences` | array<object> |  |

## Native endpoint

Through the native Jaicob API, this operation is `GET /candidates/public/[:id]` (base URL `https://api.jaicob.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-candidate.md) for the provider-specific parameters and requirements.

