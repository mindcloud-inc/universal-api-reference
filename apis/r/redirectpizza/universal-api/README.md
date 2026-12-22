# <img src="https://images.mindcloud.co/apps/icons/redirectpizza_1774887212632.png" alt="redirect.pizza logo" width="28" height="28"> redirect.pizza: Universal API

Manage redirects, email forwards, domains, and traffic analytics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/redirectpizza/latest
- **Category:** Marketing
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://redirect.pizza/
- **Vendor API docs:** https://redirect.pizza/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Team Details](actions/get-team-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/get-team-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analytics Dimension](actions/get-analytics-dimension.md) | read |  |
| [Get Analytics Hits](actions/get-analytics-hits.md) | read |  |
| [Get Analytics Raw Hits](actions/get-analytics-raw-hits.md) | read |  |
| [Get Analytics Time Series](actions/get-analytics-time-series.md) | read |  |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Automatic DNS](actions/apply-automatic-dns.md) | update |  |
| [Check Domain DNS](actions/check-domain-dns.md) | update |  |
| [Get Domain](actions/get-domain.md) | read |  |
| [List Domains](actions/list-domains.md) | read |  |

### Email Forward

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Forward](actions/create-email-forward.md) | create |  |
| [Delete Email Forward](actions/delete-email-forward.md) | delete |  |
| [Get Email Forward](actions/get-email-forward.md) | read |  |
| [List Email Forwards](actions/list-email-forwards.md) | read |  |
| [Update Email Forward](actions/update-email-forward.md) | update |  |

### Redirect

| Action | Operation | Description |
| --- | --- | --- |
| [Create Redirect](actions/create-redirect.md) | create |  |
| [Delete Redirect](actions/delete-redirect.md) | delete |  |
| [Get Redirect](actions/get-redirect.md) | read |  |
| [List Redirects](actions/list-redirects.md) | read |  |
| [Update Redirect](actions/update-redirect.md) | update |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Details](actions/get-team-details.md) | read |  |

### Utility

| Action | Operation | Description |
| --- | --- | --- |
| [Generate QR Code](actions/generate-qr-code.md) | read |  |
| [Test Redirects](actions/test-redirects.md) | read |  |

