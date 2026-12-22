# FindyMail: Find People

Finds people in FindyMail.

```
POST https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/find-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FindyMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/find-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "website": "google.com",
    "jobTitles[]": "CEO",
    "count": "2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/find-people/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "website": "google.com",
      "jobTitles[]": "CEO",
      "count": "2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `website` | string | yes | Company website to search employees for, for example google.com. Example: `google.com`. |
| `jobTitles[]` | array<string> | yes | Job titles to match, for example CEO. Example: `CEO`. |
| `count` | number | yes | Number of employee results to return. Example: `2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyName": "Ava Chen",
      "companyWebsite": "string",
      "jobTitle": "string",
      "linkedinUrl": "https://example.com",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyName` | string | Employee company name. |
| `companyWebsite` | string | Employee company website. |
| `jobTitle` | string | Employee job title. |
| `linkedinUrl` | string | Employee LinkedIn profile URL. |
| `name` | string | Employee name. |

## Native endpoint

Through the native FindyMail API, this operation is `POST /api/search/employees` (base URL `https://app.findymail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-people.md) for the provider-specific parameters and requirements.

