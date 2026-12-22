# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-15-as-16_1776279860584.png" alt="Monta logo" width="28" height="28"> Monta: Universal API

Automate EV charging, dashboards, and Monta charge point data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/monta/latest
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.monta.com
- **Vendor API docs:** https://docs.public-api.monta.com/reference/home

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Application](actions/get-current-application.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monta/actions/get-current-application/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Afir Charge Point

| Action | Operation | Description |
| --- | --- | --- |
| [List AFIR Charge Points](actions/list-afir-charge-points.md) | read | Retrieves AFIR-compliant charge points from Monta. |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Application](actions/get-current-application.md) | read | Retrieves the current application from Monta. |

### Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Get Charge](actions/get-charge.md) | read | Retrieves a charge from Monta. |
| [List Charges](actions/list-charges.md) | read | Retrieves charges from Monta. |
| [Start Charge](actions/start-charge.md) | create | Starts a new charge in Monta. |
| [Stop Charge](actions/stop-charge.md) | update | Stops an active charge in Monta. |

### Charge Kwh Consumption

| Action | Operation | Description |
| --- | --- | --- |
| [Get Charge KWh Consumption](actions/get-charge-kwh-consumption.md) | read | Retrieves charge consumption breakdowns from Monta. |

### Charge Point

| Action | Operation | Description |
| --- | --- | --- |
| [Get Charge Point](actions/get-charge-point.md) | read | Retrieves a charge point from Monta. |
| [List Charge Points](actions/list-charge-points.md) | read | Retrieves charge points from Monta. |

### Detected Location

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Location](actions/detect-location.md) | read | Detects a user's location by IP address in Monta. |

### Evse Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get EVSE Status](actions/get-evse-status.md) | read | Retrieves dynamic EVSE status from Monta. |

### Wallet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Personal Wallet](actions/get-personal-wallet.md) | read | Retrieves your personal team wallet from Monta. |

### Wallet Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet Transaction](actions/get-wallet-transaction.md) | read | Retrieves a wallet transaction from Monta. |
| [List Wallet Transactions](actions/list-wallet-transactions.md) | read | Retrieves wallet transactions from Monta. |

