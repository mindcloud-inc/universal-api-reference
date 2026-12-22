# <img src="https://images.mindcloud.co/apps/icons/icon_1776962205810.png" alt="BASIC logo" width="28" height="28"> BASIC: Universal API

BASIC: Manage projects, teams, users, and schemas

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bASIC/latest
- **Category:** IT Operations / Database
- **Actions:** 64
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://basic.tech
- **Vendor API docs:** https://docs.basic.tech/basic-restapi/basic-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get all admin projects of developer](actions/list-admin-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/list-admin-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (64)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get auth token](actions/get-auth-token.md) | create | Creates OAuth tokens in BASIC. |

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Create new API key](actions/create-new-api-key.md) | create | Creates a new API key in BASIC. |
| [Delete API key](actions/delete-api-key.md) | delete | Deletes an existing API key from BASIC. |
| [Get all keys for a project](actions/get-all-keys-for-a-project.md) | read | Retrieves project API keys from BASIC. |
| [Get specific API key](actions/get-specific-api-key.md) | read | Retrieves a specific API key from BASIC. |
| [Regenerate API key](actions/regenerate-api-key.md) | update | Regenerates an API key in BASIC. |
| [Update API key](actions/update-api-key.md) | update | Updates an existing API key in BASIC. |
| [Verify API key](actions/verify-api-key.md) | read | Verifies an API key in BASIC. |

### Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [OpenID Connect Discovery Document](actions/open-id-connect-discovery-document.md) | read | Retrieves the OpenID Connect discovery document from BASIC. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create item](actions/create-item.md) | create | Creates a new item in a BASIC table. |
| [Delete an item](actions/delete-an-item.md) | delete | Deletes an existing item from a BASIC table. |
| [Get all items in a table](actions/get-all-items-in-a-table.md) | read | Retrieves all items from a BASIC table. |
| [Get specific item in a table](actions/get-specific-item-in-a-table.md) | read | Retrieves an item from a BASIC table. |
| [Replace an item](actions/replace-an-item.md) | update | Replaces an existing item in a BASIC table. |
| [Update an item](actions/update-an-item.md) | update | Updates an existing item in a BASIC table. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Compare two schemas](actions/compare-two-schemas.md) | read | Compares two schemas in BASIC. |
| [Verify update schema](actions/verify-update-schema.md) | read | Verifies an update schema in BASIC. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Check project slug availability](actions/check-project-slug-availability.md) | read | Checks project slug availability in BASIC. |
| [Create a new project](actions/create-a-new-project.md) | create | Creates a new project in BASIC. |
| [Delete a project](actions/delete-a-project.md) | delete | Deletes an existing project from BASIC. |
| [Delete project background image](actions/delete-project-background-image.md) | delete | Deletes a project background image from BASIC. |
| [Delete project icon](actions/delete-project-icon.md) | delete | Deletes a project icon from BASIC. |
| [Delete specific settings values](actions/delete-specific-settings-values.md) | delete | Deletes specific project setting values from BASIC. |
| [Generate or update suggested schema using AI](actions/generate-or-update-suggested-schema-using-ai.md) | update | Generates or updates a suggested schema with AI in BASIC. |
| [Get client metadata document](actions/get-client-metadata-document.md) | read | Retrieves a client metadata document from BASIC. |
| [Get project details](actions/get-project-details.md) | read | Retrieves project details from BASIC. |
| [Get project DID document](actions/get-project-did-document.md) | read | Retrieves a project DID document from BASIC. |
| [Get project images](actions/get-project-images.md) | read | Retrieves project icon and background images from BASIC. |
| [Get project public profile](actions/get-project-public-profile.md) | read | Retrieves a project public profile from BASIC. |
| [Get project schema](actions/get-project-schema.md) | read | Retrieves a project schema from BASIC. |
| [Get project settings](actions/get-project-settings.md) | read | Retrieves project settings from BASIC. |
| [Get all admin projects of developer](actions/list-admin-projects.md) | read | Retrieves admin projects for the current developer in BASIC. |
| [Merge and update project schema](actions/merge-and-update-project-schema.md) | update | Merges and updates a project schema in BASIC. |
| [Update project details](actions/update-project-details.md) | update | Updates existing project details in BASIC. |
| [Update project schema](actions/update-project-schema.md) | update | Updates a project schema in BASIC. |
| [Update project settings](actions/update-project-settings.md) | update | Updates existing project settings in BASIC. |
| [Upload project background image](actions/upload-project-background-image.md) | update | Uploads a project background image to BASIC. |
| [Upload project icon](actions/upload-project-icon.md) | update | Uploads a project icon to BASIC. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Convert text to URL-friendly slug](actions/convert-text-to-url-friendly-slug.md) | read | Converts text to a URL-friendly slug in BASIC. |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [JSON Web Key Set](actions/j-son-web-key-set.md) | read | Retrieves the JSON Web Key Set from BASIC. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Redirect to sign in](actions/redirect-to-sign-in.md) | read | Retrieves an OAuth sign-in redirect from BASIC. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Check auth endpoint status](actions/check-auth-endpoint-status.md) | read | Checks the auth endpoint status in BASIC. |
| [Check Root Endpoint Status](actions/check-root-endpoint-status.md) | read | Checks the root endpoint status in BASIC. |
| [Check Utils Endpoint Status](actions/check-utils-endpoint-status.md) | read | Checks the utils endpoint status in BASIC. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Accept a team invite](actions/accept-a-team-invite.md) | create | Accepts a team invite in BASIC. |
| [Check team slug availability](actions/check-team-slug-availability.md) | read | Checks team slug availability in BASIC. |
| [Create a new team](actions/create-a-new-team.md) | create | Creates a new team in BASIC. |
| [Create a team invite](actions/create-a-team-invite.md) | create | Creates a team invite in BASIC. |
| [Delete a team](actions/delete-a-team.md) | delete | Deletes an existing team from BASIC. |
| [Delete a team invite](actions/delete-a-team-invite.md) | delete | Deletes a team invite from BASIC. |
| [Delete a team member](actions/delete-a-team-member.md) | delete | Deletes a team member from BASIC. |
| [Get team by ID](actions/get-team-by-id.md) | read | Retrieves a team by ID from BASIC. |
| [Get team invites](actions/get-team-invites.md) | read | Retrieves team invites from BASIC. |
| [Get team members](actions/get-team-members.md) | read | Retrieves team members from BASIC. |
| [Get user teams](actions/get-user-teams.md) | read | Retrieves user teams from BASIC. |
| [Update a team](actions/update-a-team.md) | update | Updates an existing team in BASIC. |
| [Update a team member](actions/update-a-team-member.md) | update | Updates an existing team member in BASIC. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a user from the project](actions/delete-a-user-from-the-project.md) | delete | Deletes a user from a BASIC project. |
| [Get all users in project](actions/get-all-users-in-project.md) | read | Retrieves project users from BASIC. |
| [Get project activity stats](actions/get-project-activity-stats.md) | read | Retrieves project activity stats from BASIC. |
| [Get user details](actions/get-user-details.md) | read | Retrieves user details from BASIC. |
| [Get user info](actions/get-user-info.md) | read | Retrieves user information from BASIC. |
| [Report a user connection to this project](actions/report-a-user-connection-to-this-project.md) | create | Records a user connection in a BASIC project. |
| [Update user metadata](actions/update-user-metadata.md) | update | Updates existing user metadata in BASIC. |

