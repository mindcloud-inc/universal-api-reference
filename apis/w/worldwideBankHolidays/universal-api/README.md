# <img src="https://images.mindcloud.co/apps/icons/worldwide-bank-holidays_1777583671084.png" alt="Worldwide Bank Holidays logo" width="28" height="28"> Worldwide Bank Holidays: Universal API

Access public holiday, bank holiday, supported country, long weekend, and upcoming holiday data from the Nager.Date public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/worldwideBankHolidays/latest
- **Category:** Productivity / Scheduling
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://date.nager.at
- **Vendor API docs:** https://date.nager.at/API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Today Public Holiday](actions/check-today-public-holiday.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldwideBankHolidays/actions/check-today-public-holiday/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "countryCode": "US"
  }
}'
```

## Actions (8)

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [Get Country Info](actions/get-country-info.md) | read |  |
| [List Available Countries](actions/list-available-countries.md) | read |  |

### Long Weekend

| Action | Operation | Description |
| --- | --- | --- |
| [List Long Weekends](actions/list-long-weekends.md) | read |  |

### Public Holiday

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Holidays](actions/list-public-holidays.md) | read |  |
| [List Upcoming Public Holidays](actions/list-upcoming-public-holidays.md) | read |  |
| [List Worldwide Upcoming Public Holidays](actions/list-worldwide-upcoming-public-holidays.md) | read |  |

### Public Holiday Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check Today Public Holiday](actions/check-today-public-holiday.md) | read |  |

### Version Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Version](actions/get-api-version.md) | read |  |

