# <img src="https://images.mindcloud.co/apps/icons/microsoft_1777495389802.png" alt="Calculate Working Day logo" width="28" height="28"> Calculate Working Day: Universal API

Calculate valid working days, next working days, month boundaries, and working-day offsets using Mightora's free Calculate Working Day API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/calculateWorkingDay/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mightora.io/calculate-working-day/
- **Vendor API docs:** https://learn.microsoft.com/en-gb/connectors/calculateworkingday/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Basic Next Working Day](actions/basic-next-working-day.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculateWorkingDay/actions/basic-next-working-day/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "2026-04-29"
  }
}'
```

## Actions (7)

### Working Day

| Action | Operation | Description |
| --- | --- | --- |
| [Basic Next Working Day](actions/basic-next-working-day.md) | read | Retrieves the next Monday-to-Friday working day. |
| [Combination Of All Calculate Working Day Endpoints](actions/combined.md) | read | Retrieves combined results from all working-day calculations. |
| [Date Difference Calculator](actions/date-difference-calculator.md) | read | Retrieves total and working-day counts between two dates. |
| [Date In X Working Days](actions/date-in-x-working-days.md) | read | Retrieves the date after a working-day offset. |
| [First And Last Working Day Of Month](actions/first-and-last-working-day-of-month.md) | read | Retrieves a month's first and last working days. |
| [Is Today A Working Day](actions/is-today-a-working-day.md) | read | Retrieves whether a date is a working day. |
| [Next Working Day](actions/next-working-day.md) | read | Retrieves the next working day using custom working-day rules. |

