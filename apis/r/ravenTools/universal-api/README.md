# <img src="https://images.mindcloud.co/apps/icons/raven-tools_1775673355028.png" alt="Raven Tools logo" width="28" height="28"> Raven Tools: Universal API

Raven Tools API wrapper for campaign domains, keywords, competitors, and link-management workflows through the documented Raven API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ravenTools/latest
- **Category:** Marketing
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://raventools.com
- **Vendor API docs:** https://api.raventools.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile Info](actions/get-profile-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/get-profile-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Competitor

| Action | Operation | Description |
| --- | --- | --- |
| [List Competitors](actions/list-competitors.md) | read | Retrieves competitors for a domain in Raven Tools. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Add Domain](actions/add-domain.md) | create | Creates a new domain in Raven Tools. |
| [Get Domain Info](actions/get-domain-info.md) | read | Retrieves details for a domain in Raven Tools. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from Raven Tools. |
| [Remove Domain](actions/remove-domain.md) | delete | Deletes an existing domain from Raven Tools. |

### Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [Add Keyword](actions/add-keyword.md) | create | Creates a new keyword for a domain in Raven Tools. |
| [List Keywords](actions/list-keywords.md) | read | Retrieves keywords for a domain in Raven Tools. |
| [List Keywords With Tags](actions/list-keywords-with-tags.md) | read | Retrieves keywords and tags for a domain in Raven Tools. |
| [Remove Keyword](actions/remove-keyword.md) | delete | Deletes a keyword from a domain in Raven Tools. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Link](actions/activate-link.md) | update | Updates a link to active in Raven Tools. |
| [Create Blog Comment Link](actions/create-blog-comment-link.md) | create | Creates a new blog comment link in Raven Tools. |
| [Create Competitor Backlink](actions/create-competitor-backlink.md) | create | Creates a new competitor backlink in Raven Tools. |
| [Create Link](actions/create-link.md) | create | Creates a new link in Raven Tools. |
| [Create Links](actions/create-links.md) | create | Creates new links in Raven Tools. |
| [Create Organic Link](actions/create-organic-link.md) | create | Creates a new organic link in Raven Tools. |
| [Create Paid Link](actions/create-paid-link.md) | create | Creates a new paid link in Raven Tools. |
| [Create Referral Link](actions/create-referral-link.md) | create | Creates a new referral link in Raven Tools. |
| [Deactivate Link](actions/deactivate-link.md) | update | Updates a link to inactive in Raven Tools. |
| [Decline Link](actions/decline-link.md) | update | Updates a link to declined in Raven Tools. |
| [Delete Link](actions/delete-link.md) | delete | Deletes an existing link from Raven Tools. |
| [Delete Links](actions/delete-links.md) | delete | Deletes existing links from Raven Tools. |
| [List Links](actions/list-links.md) | read | Retrieves links for a domain in Raven Tools. |
| [List Links By Tag](actions/list-links-by-tag.md) | read | Retrieves links by tag from Raven Tools. |
| [Queue Link](actions/queue-link.md) | create | Creates a new queued link in Raven Tools. |
| [Request Link](actions/request-link.md) | create | Creates a new requested link in Raven Tools. |
| [Update Link](actions/update-link.md) | update | Updates an existing link in Raven Tools. |
| [Update Links](actions/update-links.md) | update | Updates existing links in Raven Tools. |

### Link Import

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Links CSV](actions/upload-links-csv.md) | create | Uploads links from a CSV file to Raven Tools. |

### Link Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Link Types](actions/list-link-types.md) | read | Retrieves link types from Raven Tools. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile Info](actions/get-profile-info.md) | read | Retrieves profile details from Raven Tools. |

### Website Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Website Types](actions/list-website-types.md) | read | Retrieves website types from Raven Tools. |

