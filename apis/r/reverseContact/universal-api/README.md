# <img src="https://images.mindcloud.co/apps/icons/reverse-contact_1774648993191.png" alt="Reverse Contact logo" width="28" height="28"> Reverse Contact: Universal API

Find people, companies, emails, and social profile data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reverseContact/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.reversecontact.com
- **Vendor API docs:** https://app.reversecontact.com/docs/endpoints

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage](actions/get-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Person Comments](actions/fetch-person-comments.md) | read |  |
| [Fetch Post Comments](actions/fetch-post-comments.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Check Company Profile Status](actions/check-company-profile-status.md) | read |  |
| [Fetch Company Posts](actions/fetch-company-posts.md) | read |  |
| [Fetch Company Profile](actions/fetch-company-profile.md) | read |  |
| [Fetch Company Profile Live](actions/fetch-company-profile-live.md) | read |  |
| [Resolve Company From Domain](actions/resolve-company-from-domain.md) | read |  |
| [Search Companies](actions/search-companies.md) | read |  |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Find Professional Email](actions/find-professional-email.md) | read |  |
| [Verify Email](actions/verify-email.md) | read |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Check Person Profile Status](actions/check-person-profile-status.md) | read |  |
| [Fetch Person Profile](actions/fetch-person-profile.md) | read |  |
| [Fetch Person Profile Live](actions/fetch-person-profile-live.md) | read |  |
| [Resolve Person From Email](actions/resolve-person-from-email.md) | read |  |
| [Resolve Person From Name](actions/resolve-person-from-name.md) | read |  |
| [Search Persons](actions/search-persons.md) | read |  |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Person Posts](actions/fetch-person-posts.md) | read |  |
| [Fetch Post Details](actions/fetch-post-details.md) | read |  |

### Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Person Reactions](actions/fetch-person-reactions.md) | read |  |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read |  |

