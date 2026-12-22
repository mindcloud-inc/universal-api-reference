# <img src="https://images.mindcloud.co/apps/icons/particle-icon-512_1775584831132.png" alt="Particle logo" width="28" height="28"> Particle: Universal API

Manage Particle Cloud resources including users, devices, diagnostics, integrations, ledgers, logic functions, products, SIMs, and environment variables.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/particle/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 58
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://particle.io
- **Vendor API docs:** https://docs.particle.io/reference/cloud-apis/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/particle/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (58)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Current Access Token](actions/delete-current-access-token.md) | delete |  |
| [Get Current Access Token](actions/get-current-access-token.md) | read |  |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Call Device Function](actions/call-device-function.md) | update |  |
| [Get Device](actions/get-device.md) | read |  |
| [Get Device Variable](actions/get-device-variable.md) | read |  |
| [Import Devices into Product](actions/import-devices-into-product.md) | create |  |
| [List Device Events](actions/list-device-events.md) | read |  |
| [List Devices](actions/list-devices.md) | read |  |
| [Ping Device](actions/ping-device.md) | update |  |
| [Rename Device](actions/rename-device.md) | update |  |
| [Unclaim Device](actions/unclaim-device.md) | delete |  |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Secret](actions/create-secret.md) | create |  |
| [Delete Secret](actions/delete-secret.md) | delete |  |
| [Get Secret](actions/get-secret.md) | read |  |
| [List Secrets](actions/list-secrets.md) | read |  |
| [Update Secret](actions/update-secret.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ledger](actions/create-ledger.md) | create |  |
| [Create Logic Function](actions/create-logic-function.md) | create |  |
| [Delete Environment Variable](actions/delete-environment-variable.md) | delete |  |
| [Delete Integration](actions/delete-integration.md) | delete |  |
| [Delete Ledger](actions/delete-ledger.md) | delete |  |
| [Delete Ledger Instance](actions/delete-ledger-instance.md) | delete |  |
| [Delete Logic Function](actions/delete-logic-function.md) | delete |  |
| [Get Cellular Network Status](actions/get-cellular-network-status.md) | read |  |
| [Get Integration](actions/get-integration.md) | read |  |
| [Get Ledger](actions/get-ledger.md) | read |  |
| [Get Ledger Instance](actions/get-ledger-instance.md) | read |  |
| [Get Ledger Version](actions/get-ledger-version.md) | read |  |
| [Get Library](actions/get-library.md) | read |  |
| [Get Logic Function](actions/get-logic-function.md) | read |  |
| [Get SIM Data Usage](actions/get-sim-data-usage.md) | read |  |
| [Get SIM Information](actions/get-sim-information.md) | read |  |
| [List Account Events](actions/list-account-events.md) | read |  |
| [List Environment Variables](actions/list-environment-variables.md) | read |  |
| [List Integrations](actions/list-integrations.md) | read |  |
| [List Ledger Instances](actions/list-ledger-instances.md) | read |  |
| [List Ledger Versions](actions/list-ledger-versions.md) | read |  |
| [List Ledgers](actions/list-ledgers.md) | read |  |
| [List Libraries](actions/list-libraries.md) | read |  |
| [List Library Versions](actions/list-library-versions.md) | read |  |
| [List Logic Functions](actions/list-logic-functions.md) | read |  |
| [List Products](actions/list-products.md) | read |  |
| [List SIM Cards](actions/list-sim-cards.md) | read |  |
| [Look Up Device Identification by Serial Number](actions/look-up-device-identification-by-serial-number.md) | read |  |
| [Release SIM from Account](actions/release-sim-from-account.md) | delete |  |
| [Render Environment Variables](actions/render-environment-variables.md) | read |  |
| [Roll Out Environment Variables](actions/roll-out-environment-variables.md) | update |  |
| [Test Integration](actions/test-integration.md) | update |  |
| [Update Integration](actions/update-integration.md) | update |  |
| [Update Ledger](actions/update-ledger.md) | update |  |
| [Update Ledger Instance](actions/update-ledger-instance.md) | update |  |
| [Update Logic Function](actions/update-logic-function.md) | update |  |
| [Update SIM](actions/update-sim.md) | update |  |
| [Upsert Environment Variable](actions/upsert-environment-variable.md) | update |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhooks](actions/delete-webhooks.md) | delete |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

