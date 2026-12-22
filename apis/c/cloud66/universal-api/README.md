# <img src="https://images.mindcloud.co/apps/icons/cloud66_1775071063641.png" alt="Cloud 66 logo" width="28" height="28"> Cloud 66: Universal API

Deploy, manage, and scale applications on your own servers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloud66/latest
- **Category:** IT Operations / DevOps
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cloud66.com
- **Vendor API docs:** https://developers.cloud66.com/v3/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloud66/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Authenticated User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated user from your Cloud 66 account. |

### Database

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database](actions/create-database.md) | create | Creates a database in your Cloud 66 account. |
| [Delete Database](actions/delete-database.md) | delete | Deletes a database from your Cloud 66 account. |
| [List Databases](actions/list-databases.md) | read | Retrieves databases from your Cloud 66 account. |

### Database User

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database User](actions/create-database-user.md) | create | Creates a database user in your Cloud 66 account. |
| [Delete Database User](actions/delete-database-user.md) | delete | Deletes a database user from your Cloud 66 account. |
| [List Database Users](actions/list-database-users.md) | read | Retrieves database users from your Cloud 66 account. |
| [Regenerate Database User Password](actions/regenerate-database-user-password.md) | update | Regenerates a database user password in Cloud 66. |

### Environment Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Add Environment Variable](actions/add-environment-variable.md) | create | Creates an environment variable in your Cloud 66 account. |
| [Delete Environment Variable](actions/delete-environment-variable.md) | delete | Deletes an environment variable from your Cloud 66 account. |
| [Get Environment Variable](actions/get-environment-variable.md) | read | Retrieves an environment variable from your Cloud 66 account. |
| [List Environment Variables](actions/list-environment-variables.md) | read | Retrieves environment variables from your Cloud 66 account. |
| [Update Environment Variable](actions/update-environment-variable.md) | update | Updates an environment variable in your Cloud 66 account. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Services](actions/list-services.md) | read | Retrieves services from your Cloud 66 account. |

### Ssl Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [Create SSL Certificate](actions/create-ssl-certificate.md) | create | Creates an SSL certificate in your Cloud 66 account. |
| [Delete SSL Certificate](actions/delete-ssl-certificate.md) | delete | Deletes an SSL certificate from your Cloud 66 account. |
| [Get SSL Certificate](actions/get-ssl-certificate.md) | read | Retrieves an SSL certificate from your Cloud 66 account. |
| [List SSL Certificates](actions/list-ssl-certificates.md) | read | Retrieves SSL certificates from your Cloud 66 account. |
| [Update SSL Certificate](actions/update-ssl-certificate.md) | update | Updates an SSL certificate in your Cloud 66 account. |

### Stack Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stack Setting](actions/get-stack-setting.md) | read | Retrieves a stack setting from your Cloud 66 account. |
| [List Stack Settings](actions/list-stack-settings.md) | read | Retrieves stack settings from your Cloud 66 account. |
| [Update Stack Setting](actions/update-stack-setting.md) | update | Updates a stack setting in your Cloud 66 account. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from your Cloud 66 account. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Deployment](actions/cancel-deployment.md) | delete | Cancels a deployment in your Cloud 66 account. |
| [Create Backup](actions/create-backup.md) | create | Creates a backup for a Cloud 66 stack. |
| [Get Deployment](actions/get-deployment.md) | read | Retrieves a deployment from your Cloud 66 account. |
| [Get Server](actions/get-server.md) | read | Retrieves a server from your Cloud 66 account. |
| [Get Stack](actions/get-stack.md) | read | Retrieves a stack from your Cloud 66 account. |
| [Get Stack Action](actions/get-stack-action.md) | read | Retrieves a stack action from your Cloud 66 account. |
| [Import Backup](actions/import-backup.md) | create | Imports a backup into a Cloud 66 stack. |
| [List Backups](actions/list-backups.md) | read | Retrieves backups from your Cloud 66 account. |
| [List Deployments](actions/list-deployments.md) | read | Retrieves deployments from your Cloud 66 account. |
| [List Processes](actions/list-processes.md) | read | Retrieves processes from your Cloud 66 account. |
| [List Server Groups](actions/list-server-groups.md) | read | Retrieves server groups from your Cloud 66 account. |
| [List Servers](actions/list-servers.md) | read | Retrieves servers from your Cloud 66 account. |
| [List Stack Actions](actions/list-stack-actions.md) | read | Retrieves stack actions from your Cloud 66 account. |
| [List Stacks](actions/list-stacks.md) | read | Retrieves stacks from your Cloud 66 account. |
| [Reboot Server](actions/reboot-server.md) | update | Reboots a server in your Cloud 66 account. |
| [Redeploy Stack](actions/redeploy-stack.md) | create | Redeploys a stack in your Cloud 66 account. |
| [Scale Process](actions/scale-process.md) | update | Scales a process in your Cloud 66 account. |

