# <img src="https://images.mindcloud.co/apps/icons/ca504eb965b366981679016924e0d709deb6768f-563x108_1777497589297.png" alt="Doppler Farhan Latif logo" width="28" height="28"> Doppler Farhan Latif: Universal API

Manage secrets and app configuration

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dopplerFarhanLatif/latest
- **Category:** IT Operations / DevOps
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.doppler.com
- **Vendor API docs:** https://docs.doppler.com/reference/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dopplerFarhanLatif/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Config Log](actions/get-config-log.md) | read | Retrieves a config log from Doppler. |
| [List Config Logs](actions/list-config-logs.md) | read | Retrieves config logs from Doppler. |

### Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get Config](actions/get-config.md) | read | Retrieves config details from Doppler. |
| [List Configs](actions/list-configs.md) | read | Retrieves configs from a Doppler project. |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [List Environments](actions/list-environments.md) | read | Retrieves environments from a Doppler project. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves project details from Doppler. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Doppler. |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Secret](actions/delete-secret.md) | delete | Deletes an existing secret from a Doppler config. |
| [Get Secret](actions/get-secret.md) | read | Retrieves a secret from a Doppler config. |
| [List Secret Names](actions/list-secret-names.md) | read | Retrieves secret names from a Doppler config. |
| [List Secrets](actions/list-secrets.md) | read | Retrieves secrets from a Doppler config. |
| [Update Secret Note](actions/update-secret-note.md) | update | Updates a secret note in Doppler. |
| [Update Secrets](actions/update-secrets.md) | update | Updates or creates secrets in a Doppler config. |

