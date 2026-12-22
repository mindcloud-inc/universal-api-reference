# <img src="https://images.mindcloud.co/apps/icons/rocket-reach_1773695257807.png" alt="RocketReach logo" width="28" height="28"> RocketReach: Universal API

Search people, companies, and contact data with RocketReach

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rocketReach/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rocketreach.co
- **Vendor API docs:** https://docs.rocketreach.co/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Person Lookup Status](actions/check-person-lookup-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketReach/actions/check-person-lookup-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from RocketReach. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create | Creates a RocketReach API key. |

### Bulk Person Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Lookup Universal People](actions/bulk-lookup-universal-people.md) | create | Creates a RocketReach Universal bulk people lookup. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Company](actions/lookup-company.md) | read | Retrieves a company from RocketReach. |
| [Search Companies](actions/search-companies.md) | read | Finds companies in RocketReach. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Universal Company](actions/lookup-universal-company.md) | read | Retrieves a company from RocketReach Universal lookup. |
| [Search Universal Companies](actions/search-universal-companies.md) | read | Finds companies in RocketReach Universal search. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Lookup People](actions/bulk-lookup-people.md) | create | Creates a RocketReach bulk people lookup. |
| [Check Person Lookup Status](actions/check-person-lookup-status.md) | read | Retrieves person lookup status from RocketReach. |
| [Lookup Person](actions/lookup-person.md) | read | Retrieves a person from RocketReach. |
| [Lookup Universal Person](actions/lookup-universal-person.md) | read | Retrieves a person from RocketReach Universal lookup. |
| [Search People](actions/search-people.md) | read | Finds people in RocketReach. |
| [Search Universal People](actions/search-universal-people.md) | read | Finds people in RocketReach Universal search. |

### Person And Company

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Person And Company](actions/lookup-person-and-company.md) | read | Retrieves a person and company from RocketReach. |

### Person Lookup Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check Universal Person Lookup Status](actions/check-universal-person-lookup-status.md) | read | Retrieves Universal person lookup status from RocketReach. |

### Universal Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Universal Account](actions/get-universal-account.md) | read | Retrieves universal account details from RocketReach. |

