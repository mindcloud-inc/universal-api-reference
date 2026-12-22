# QuestionPro Surveys: Get Organization



```
POST https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuestionPro Surveys `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "1234567"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "1234567"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | number | yes | The QuestionPro organization ID. Example: `1234567`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountRepEmail": "ava@example.com",
      "dashboardUserCount": 1,
      "license": "string",
      "name": "Ava Chen",
      "organizationID": 1,
      "primaryAccountID": 1,
      "primaryAccountUsername": "Ava Chen",
      "shortUrl": "https://example.com",
      "smtpRelay": "string",
      "styleSheet": "string",
      "usage": {},
      "userCount": 1,
      "welcomeHTML": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountRepEmail` | string |  |
| `dashboardUserCount` | number |  |
| `license` | string |  |
| `name` | string |  |
| `organizationID` | number |  |
| `primaryAccountID` | number |  |
| `primaryAccountUsername` | string |  |
| `shortUrl` | string |  |
| `smtpRelay` | string |  |
| `styleSheet` | string |  |
| `usage` | object |  |
| `userCount` | number |  |
| `welcomeHTML` | string |  |

## Native endpoint

Through the native QuestionPro Surveys API, this operation is `GET organizations/:organizationId` (base URL `https://api.questionpro.com/a/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

