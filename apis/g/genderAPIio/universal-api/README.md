# <img src="https://images.mindcloud.co/apps/icons/apps_1781896357020.png" alt="GenderAPI.io logo" width="28" height="28"> GenderAPI.io: Universal API

Infer gender and validate phone numbers from names, emails, and usernames

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/genderAPIio/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.genderapi.io/
- **Vendor API docs:** https://www.genderapi.io/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Remaining Credits](actions/get-remaining-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/genderAPIio/actions/get-remaining-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Remaining Credits](actions/get-remaining-credits.md) | read | Retrieves remaining API credits from GenderAPI.io. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gender by Email](actions/get-gender-by-email.md) | read | Retrieves gender details from GenderAPI.io by email address. |
| [Get Gender by Email Batch](actions/get-gender-by-email-batch.md) | read | Retrieves gender details from GenderAPI.io for multiple email addresses. |
| [Get Gender by Email (GET)](actions/get-gender-by-email-get.md) | read | Retrieves gender details from GenderAPI.io by email address. |
| [Get Gender by Name](actions/get-gender-by-name.md) | read | Retrieves gender details from GenderAPI.io by name. |
| [Get Gender by Name Batch](actions/get-gender-by-name-batch.md) | read | Retrieves gender details from GenderAPI.io for multiple names. |
| [Get Gender by Name (GET)](actions/get-gender-by-name-get.md) | read | Retrieves gender details from GenderAPI.io by name. |
| [Get Gender by Username](actions/get-gender-by-username.md) | read | Retrieves gender details from GenderAPI.io by username. |
| [Get Gender by Username Batch](actions/get-gender-by-username-batch.md) | read | Retrieves gender details from GenderAPI.io for multiple usernames. |
| [Get Gender by Username (GET)](actions/get-gender-by-username-get.md) | read | Retrieves gender details from GenderAPI.io by username. |
| [Validate Phone Number](actions/validate-phone-number.md) | read | Retrieves phone validation details from GenderAPI.io. |
| [Validate Phone Number (GET)](actions/validate-phone-number-get.md) | read | Retrieves phone validation details from GenderAPI.io. |

