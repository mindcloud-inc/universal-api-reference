# <img src="https://images.mindcloud.co/apps/icons/give-forms_1774646838396.png" alt="GiveForms logo" width="28" height="28"> GiveForms: Universal API

Create donation forms and manage nonprofit fundraising

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/giveForms/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.giveforms.com/
- **Vendor API docs:** https://www.giveforms.com/support-article/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Donations](actions/list-donations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giveForms/actions/list-donations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (1)

### Donation

| Action | Operation | Description |
| --- | --- | --- |
| [List Donations](actions/list-donations.md) | read | Finds donations for your organization in GiveForms. |

