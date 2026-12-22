# <img src="https://images.mindcloud.co/apps/icons/vercel_1775838299601.png" alt="Vercel logo" width="28" height="28"> Vercel: Universal API

Deploy web projects and manage domains, teams, and edge configs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vercel/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vercel.com
- **Vendor API docs:** https://vercel.com/docs/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vercel/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Alias

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Alias](actions/assign-alias.md) | create | Assigns an alias to a Vercel deployment. |
| [Delete Alias](actions/delete-alias.md) | delete | Deletes an existing alias from Vercel. |
| [Get Alias](actions/get-alias.md) | read | Retrieves an alias record from Vercel. |
| [List Aliases](actions/list-aliases.md) | read | Retrieves all alias records from Vercel. |

### Deployment

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Deployment](actions/cancel-deployment.md) | update | Cancels an existing deployment in Vercel. |
| [Create Deployment](actions/create-deployment.md) | create | Creates a new deployment in Vercel. |
| [Delete Deployment](actions/delete-deployment.md) | delete | Deletes an existing deployment from Vercel. |
| [Get Deployment](actions/get-deployment.md) | read | Retrieves a deployment record from Vercel. |
| [List Deployments](actions/list-deployments.md) | read | Retrieves all deployment records from Vercel. |

### Deployment Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deployment Events](actions/get-deployment-events.md) | read | Retrieves deployment events for a Vercel deployment. |

### Deployment File

| Action | Operation | Description |
| --- | --- | --- |
| [List Deployment Files](actions/list-deployment-files.md) | read | Retrieves all deployment files from Vercel. |

### Dns Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create DNS Record](actions/create-dns-record.md) | create | Creates a DNS record in Vercel. |
| [Delete DNS Record](actions/delete-dns-record.md) | delete | Deletes an existing DNS record from Vercel. |
| [List DNS Records](actions/list-dns-records.md) | read | Retrieves all DNS records from Vercel. |
| [Update DNS Record](actions/update-dns-record.md) | update | Updates an existing DNS record in Vercel. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Add Domain](actions/add-domain.md) | create | Adds an existing domain to Vercel. |
| [Delete Domain](actions/delete-domain.md) | delete | Deletes an existing domain from Vercel. |
| [Get Domain](actions/get-domain.md) | read | Retrieves a domain record from Vercel. |
| [List Domains](actions/list-domains.md) | read | Retrieves all domain records from Vercel. |

### Domain Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Config](actions/get-domain-config.md) | read | Retrieves a domain configuration from Vercel. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Vercel. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Vercel. |
| [Get Project](actions/get-project.md) | read | Retrieves a project record from Vercel. |
| [List Projects](actions/list-projects.md) | read | Retrieves all project records from Vercel. |
| [Pause Project](actions/pause-project.md) | update | Pauses an existing project in Vercel. |
| [Unpause Project](actions/unpause-project.md) | update | Unpauses an existing project in Vercel. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Vercel. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Domain](actions/add-project-domain.md) | create | Adds a domain to a Vercel project. |
| [Create Project Env Vars](actions/create-project-env-vars.md) | create | Creates project environment variables in Vercel. |
| [Delete Project Env Var](actions/delete-project-env-var.md) | delete | Deletes an existing project environment variable from Vercel. |
| [Get Project Domain](actions/get-project-domain.md) | read | Retrieves a project domain from Vercel. |
| [Get Project Env Var](actions/get-project-env-var.md) | read | Retrieves a project environment variable from Vercel. |
| [List Project Domains](actions/list-project-domains.md) | read | Retrieves all project domains from Vercel. |
| [List Project Env Vars](actions/list-project-env-vars.md) | read | Retrieves project environment variables from Vercel. |
| [Remove Project Domain](actions/remove-project-domain.md) | delete | Removes a domain from a Vercel project. |
| [Update Project Domain](actions/update-project-domain.md) | update | Updates an existing project domain in Vercel. |
| [Update Project Env Var](actions/update-project-env-var.md) | update | Updates an existing project environment variable in Vercel. |
| [Verify Project Domain](actions/verify-project-domain.md) | update | Verifies a project domain in Vercel. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves all team records from Vercel. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves the authenticated user from Vercel. |

