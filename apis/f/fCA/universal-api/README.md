# <img src="https://images.mindcloud.co/apps/icons/favicon-register-fca-org-uk-48x48_1777914696210.png" alt="FCA logo" width="28" height="28"> FCA: Universal API

Access the UK Financial Conduct Authority Financial Services Register to search firms, individuals, funds, and regulated markets, and retrieve register details such as permissions, requirements, addresses, associated individuals, disciplinary history, passports, waivers, exclusions, and fund subfunds.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fCA/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fca.org.uk/
- **Vendor API docs:** https://register.fca.org.uk/Developer/s/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List regulated markets](actions/list-regulated-markets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fCA/actions/list-regulated-markets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Appointed Representative

| Action | Operation | Description |
| --- | --- | --- |
| [List firm appointed representatives](actions/list-firm-appointed-representatives.md) | read |  |

### Controlled Function

| Action | Operation | Description |
| --- | --- | --- |
| [List firm controlled functions](actions/list-firm-controlled-functions.md) | read |  |

### Firm

| Action | Operation | Description |
| --- | --- | --- |
| [Get firm](actions/get-firm.md) | read |  |
| [Search firms](actions/search-firms.md) | read |  |

### Firm Address

| Action | Operation | Description |
| --- | --- | --- |
| [List firm addresses](actions/list-firm-addresses.md) | read |  |

### Firm Disciplinary History

| Action | Operation | Description |
| --- | --- | --- |
| [List firm disciplinary history](actions/list-firm-disciplinary-history.md) | read |  |

### Firm Exclusion

| Action | Operation | Description |
| --- | --- | --- |
| [List firm exclusions](actions/list-firm-exclusions.md) | read |  |

### Firm Individual

| Action | Operation | Description |
| --- | --- | --- |
| [List firm individuals](actions/list-firm-individuals.md) | read |  |

### Firm Name

| Action | Operation | Description |
| --- | --- | --- |
| [List firm names](actions/list-firm-names.md) | read |  |

### Firm Passport

| Action | Operation | Description |
| --- | --- | --- |
| [List firm passports](actions/list-firm-passports.md) | read |  |

### Firm Passport Permission

| Action | Operation | Description |
| --- | --- | --- |
| [List firm passport permissions](actions/list-firm-passport-permissions.md) | read |  |

### Firm Permission

| Action | Operation | Description |
| --- | --- | --- |
| [List firm permissions](actions/list-firm-permissions.md) | read |  |

### Firm Regulator

| Action | Operation | Description |
| --- | --- | --- |
| [List firm regulators](actions/list-firm-regulators.md) | read |  |

### Firm Requirement

| Action | Operation | Description |
| --- | --- | --- |
| [List firm requirements](actions/list-firm-requirements.md) | read |  |

### Firm Waiver

| Action | Operation | Description |
| --- | --- | --- |
| [List firm waivers](actions/list-firm-waivers.md) | read |  |

### Fund

| Action | Operation | Description |
| --- | --- | --- |
| [Get fund](actions/get-fund.md) | read |  |
| [Search funds](actions/search-funds.md) | read |  |

### Fund Name

| Action | Operation | Description |
| --- | --- | --- |
| [List fund names](actions/list-fund-names.md) | read |  |

### Individual

| Action | Operation | Description |
| --- | --- | --- |
| [Get individual](actions/get-individual.md) | read |  |
| [Search individuals](actions/search-individuals.md) | read |  |

### Individual Controlled Function

| Action | Operation | Description |
| --- | --- | --- |
| [List individual controlled functions](actions/list-individual-controlled-functions.md) | read |  |

### Individual Disciplinary History

| Action | Operation | Description |
| --- | --- | --- |
| [List individual disciplinary history](actions/list-individual-disciplinary-history.md) | read |  |

### Investment Type

| Action | Operation | Description |
| --- | --- | --- |
| [List firm requirement investment types](actions/list-firm-requirement-investment-types.md) | read |  |

### Regulated Market

| Action | Operation | Description |
| --- | --- | --- |
| [List regulated markets](actions/list-regulated-markets.md) | read |  |

### Subfund

| Action | Operation | Description |
| --- | --- | --- |
| [List fund subfunds](actions/list-fund-subfunds.md) | read |  |

