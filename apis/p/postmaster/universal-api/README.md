# <img src="https://images.mindcloud.co/apps/icons/postmaster_1775736264551.png" alt="Postmaster+ logo" width="28" height="28"> Postmaster+: Universal API

Postmaster+ provides team-scoped email deliverability monitoring, email intelligence, blocklist scanning, and screenshot capture APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/postmaster/latest
- **Category:** Communication / Email Communications
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://postmasterplus.app
- **Vendor API docs:** https://postmasterplus.app/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Domains](actions/retrieve-domains.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (14)

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Single Email](actions/delete-single-email.md) | delete | Deletes single email intelligence from Postmaster+. |
| [Retrieve Single Email](actions/retrieve-single-email.md) | read | Retrieves single email intelligence from Postmaster+. |
| [Scan Single Email](actions/scan-single-email.md) | create | Scans a single email in Postmaster+. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Screenshot](actions/get-screenshot.md) | read | Retrieves a screenshot from the Postmaster+ API. |
| [List Screenshots](actions/list-screenshots.md) | read | Retrieves screenshots from the Postmaster+ API. |
| [Take Screenshot](actions/take-screenshot.md) | create | Takes a screenshot with the Postmaster+ API. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Blocklist Scan Status](actions/retrieve-blocklist-scan-status.md) | read | Retrieves blocklist scan status from Postmaster+. |
| [Start Blocklist Scan](actions/start-blocklist-scan.md) | create | Starts a blocklist scan in Postmaster+. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Domain](actions/retrieve-domain.md) | read | Retrieves domain details from the Postmaster+ API. |
| [Retrieve Domain Feed](actions/retrieve-domain-feed.md) | read | Retrieves feed items for a domain in Postmaster+. |
| [Retrieve Domains](actions/retrieve-domains.md) | read | Retrieves available domains from the Postmaster+ API. |
| [Retrieve IPs](actions/retrieve-i-ps.md) | read | Retrieves IP records from the Postmaster+ API. |
| [Retrieve IP](actions/retrieve-ip.md) | read | Retrieves IP details from the Postmaster+ API. |
| [Retrieve IP Feed](actions/retrieve-ip-feed.md) | read | Retrieves feed items for an IP in Postmaster+. |

