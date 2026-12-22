# FindyMail: Find Email

Finds a verified email in FindyMail.

```
POST https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/find-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FindyMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/find-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Elon Musk",
    "domain": "tesla.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/find-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Elon Musk",
      "domain": "tesla.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Full name of the person, for example John Doe. Example: `Elon Musk`. |
| `domain` | string | yes | Company domain, for example example.com. Example: `tesla.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": {
        "city": "string",
        "company": "string",
        "company_city": "string",
        "company_country": "string",
        "company_region": "string",
        "country": "string",
        "domain": "string",
        "email": "ava@example.com",
        "id": 1,
        "job_title": "string",
        "linkedin_url": "https://example.com",
        "name": "Ava Chen",
        "region": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact.city` | string | Contact city. |
| `contact.company` | string | Company name returned for the contact. |
| `contact.company_city` | string | Company city returned for the contact. |
| `contact.company_country` | string | Company country returned for the contact. |
| `contact.company_region` | string | Company region returned for the contact. |
| `contact.country` | string | Contact country. |
| `contact.domain` | string | Company domain returned for the contact. |
| `contact.email` | string | Verified email address returned for the contact, or null when no email is found. |
| `contact.id` | number | FindyMail contact identifier. |
| `contact.job_title` | string | Job title returned for the contact. |
| `contact.linkedin_url` | string | LinkedIn URL returned for the contact. |
| `contact.name` | string | Name returned for the contact. |
| `contact.region` | string | Contact region. |

## Native endpoint

Through the native FindyMail API, this operation is `POST /api/search/name` (base URL `https://app.findymail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-email.md) for the provider-specific parameters and requirements.

