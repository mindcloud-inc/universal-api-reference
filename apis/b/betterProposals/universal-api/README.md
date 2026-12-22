# <img src="https://images.mindcloud.co/apps/icons/better-proposals_1773335275658.png" alt="Better Proposals logo" width="28" height="28"> Better Proposals: Universal API

Create, send, track, and sign Better Proposals proposals and quotes from MindCloud using the official Better Proposals API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/betterProposals/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://betterproposals.io
- **Vendor API docs:** https://betterproposals.io/resources/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Settings](actions/get-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a company in Better Proposals. |
| [Get Company Details](actions/get-company-details.md) | read | Retrieves company details from Better Proposals. |
| [List Companies](actions/list-companies.md) | read | Retrieves all companies from Better Proposals. |

### Currencies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Currency Details](actions/get-currency-details.md) | read | Retrieves currency details from Better Proposals. |
| [List Currencies](actions/list-currencies.md) | read | Retrieves currencies from Better Proposals. |

### Document Types

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Type](actions/create-document-type.md) | create | Creates a document type in Better Proposals. |
| [List Document Types](actions/list-document-types.md) | read | Retrieves document types from Better Proposals. |

### Proposals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Proposal](actions/create-proposal.md) | create | Creates a proposal in Better Proposals. |
| [Create Proposal Cover](actions/create-proposal-cover.md) | create | Creates a proposal cover in Better Proposals. |
| [Get Proposal Details](actions/get-proposal-details.md) | read | Retrieves proposal details from Better Proposals. |
| [List New Proposals](actions/list-new-proposals.md) | read | Retrieves new proposals from Better Proposals. |
| [List Opened Proposals](actions/list-opened-proposals.md) | read | Retrieves opened proposals from Better Proposals. |
| [List Proposals](actions/list-proposals.md) | read | Retrieves all proposals from Better Proposals. |
| [List Sent Proposals](actions/list-sent-proposals.md) | read | Retrieves sent proposals from Better Proposals. |
| [List Signed Proposals](actions/list-signed-proposals.md) | read | Retrieves signed proposals from Better Proposals. |

### Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote](actions/create-quote.md) | create | Creates a quote in Better Proposals. |
| [Get Quote Details](actions/get-quote-details.md) | read | Retrieves quote details from Better Proposals. |
| [List Quotes](actions/list-quotes.md) | read | Retrieves all quotes from Better Proposals. |

### Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brand Settings](actions/get-brand-settings.md) | read | Retrieves brand settings from Better Proposals. |
| [Get Custom Merge Tags](actions/get-custom-merge-tags.md) | read | Retrieves custom merge tags from Better Proposals. |
| [Get Settings](actions/get-settings.md) | read | Retrieves account settings from Better Proposals. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template Details](actions/get-template-details.md) | read | Retrieves template details from Better Proposals. |
| [List Templates](actions/list-templates.md) | read | Retrieves all templates from Better Proposals. |

