# Jaicob: Create Application



```
POST https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/create-application/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jaicob `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/create-application/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vacancyId": "string",
    "applicantDetails": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/create-application/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vacancyId": "string",
      "applicantDetails": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `vacancyId` | string | yes | Vacancy identifier. |
| `applicantDetails` | object | yes | Applicant identity and contact details. |
| `function` | string | no |  |
| `description` | string | no |  |
| `resumeUrl` | string | no |  |
| `workExperiences[]` | array<object> | no |  |
| `educations[]` | array<object> | no |  |
| `certifications[]` | array<object> | no |  |
| `appliedWith` | string | no |  |
| `coverLetter` | string | no |  |
| `remarks` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |

## Native endpoint

Through the native Jaicob API, this operation is `POST /applications/[:vacancyId]` (base URL `https://api.jaicob.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-application.md) for the provider-specific parameters and requirements.

