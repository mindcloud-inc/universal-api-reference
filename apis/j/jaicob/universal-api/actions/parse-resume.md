# Jaicob: Parse Resume



```
POST https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/parse-resume/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jaicob `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/parse-resume/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resume": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/parse-resume/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resume": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | no | Optional idempotency or trace identifier. |
| `resume` | file | yes | Resume file to parse. |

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
      "companyId": "string",
      "description": "string",
      "educations": [
        {}
      ],
      "function": "string",
      "languages": [
        {}
      ],
      "linkedInSlug": "https://example.com",
      "resumeUrl": "https://example.com",
      "skills": [
        {}
      ],
      "tags": [
        "string"
      ],
      "userId": "string",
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
| `companyId` | string |  |
| `description` | string |  |
| `educations` | array<object> |  |
| `function` | string |  |
| `languages` | array<object> |  |
| `linkedInSlug` | string |  |
| `resumeUrl` | string |  |
| `skills` | array<object> |  |
| `tags` | array<string> |  |
| `userId` | string |  |
| `workExperiences` | array<object> |  |

## Native endpoint

Through the native Jaicob API, this operation is `POST /file/resume` (base URL `https://api.jaicob.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/parse-resume.md) for the provider-specific parameters and requirements.

