# <img src="https://images.mindcloud.co/apps/icons/mightora-io-logo4-200x900-invert_1777484831858.png" alt="Email Domain Checker logo" width="28" height="28"> Email Domain Checker: Universal API

Check email domains for deliverability and validity

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/emailDomainChecker/latest
- **Category:** Communication / Email Communications
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mightora.io/tools/power-automate-connectors/email-domain-checker/
- **Vendor API docs:** https://mightora.io/tools/power-automate-connectors/email-domain-checker/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Domain](actions/check-domain.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailDomainChecker/actions/check-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "mightora.io"
  }
}'
```

## Actions (1)

### Email Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Check Domain](actions/check-domain.md) | read |  |

