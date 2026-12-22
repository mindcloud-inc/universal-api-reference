# <img src="https://images.mindcloud.co/apps/icons/cropped-favikona-01-32x32_1775684762279.png" alt="RECRU logo" width="28" height="28"> RECRU: Universal API

Recruiting software for managing candidates, hiring workflows, and backoffice recruiting operations in RECRU.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rECRU/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.recruhr.com/
- **Vendor API docs:** https://mindclo.recru.eu/api/index/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Echo Text](actions/echo-text.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rECRU/actions/echo-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

## Actions (21)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Login](actions/login.md) | read |  |

### Unknown Object

| Action | Operation | Description |
| --- | --- | --- |
| [Add Newsletter Unsubscribe](actions/add-newsletter-unsubscribe.md) | create |  |
| [Echo Text](actions/echo-text.md) | read |  |
| [Get Allowed Mobile App Menu Items](actions/get-allowed-mobile-app-menu-items.md) | read |  |
| [Get Client Save Metadata](actions/get-client-save-metadata.md) | read |  |
| [Get Colors](actions/get-colors.md) | read |  |
| [Get Country Pairs](actions/get-country-pairs.md) | read |  |
| [Get Event Types](actions/get-event-types.md) | read |  |
| [Get Jobseeker Apply Metadata](actions/get-jobseeker-apply-metadata.md) | read |  |
| [Get Jobseeker Save Metadata](actions/get-jobseeker-save-metadata.md) | read |  |
| [Get Jobseeker Sources](actions/get-jobseeker-sources.md) | read |  |
| [Get Locales](actions/get-locales.md) | read |  |
| [Get Multiple Codebooks](actions/get-multiple-codebooks.md) | read |  |
| [Get Project Close Reasons](actions/get-project-close-reasons.md) | read |  |
| [Get Project Save Metadata](actions/get-project-save-metadata.md) | read |  |
| [Get Rejection Reasons](actions/get-rejection-reasons.md) | read |  |
| [Get SK NACE Pairs](actions/get-sk-nace-pairs.md) | read |  |
| [Get User Name Pairs](actions/get-user-name-pairs.md) | read |  |
| [Ping](actions/ping.md) | read |  |
| [Remove Newsletter Unsubscribe](actions/remove-newsletter-unsubscribe.md) | delete |  |
| [Set Viewed Tour](actions/set-viewed-tour.md) | update |  |

