# <img src="https://images.mindcloud.co/apps/icons/instant_1776178290751.png" alt="Instant logo" width="28" height="28"> Instant: Universal API

Query, write, and manage Instant data, users, and storage

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/instant/latest
- **Category:** IT Operations / Database
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.instantdb.com
- **Vendor API docs:** https://www.instantdb.com/docs/http-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Query Records](actions/query-records.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instant/actions/query-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": {}
  }
}'
```

## Actions (30)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Instant storage. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Instant storage. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Files](actions/delete-files.md) | delete | Deletes multiple files from Instant storage. |
| [List Files](actions/list-files.md) | read | Retrieves files from Instant storage. |

### Magic Code

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Magic Code](actions/create-custom-magic-code.md) | create | Creates a custom magic code in Instant. |
| [Send Magic Code](actions/send-magic-code.md) | create | Sends a magic code with Instant email. |

### Records

| Action | Operation | Description |
| --- | --- | --- |
| [Query Records](actions/query-records.md) | read | Retrieves records from Instant with an InstaQL query. |
| [Query Records As Email](actions/query-records-as-email.md) | read | Retrieves records from Instant as a user by email. |
| [Query Records As Guest](actions/query-records-as-guest.md) | read | Retrieves records from Instant with guest permissions. |
| [Query Records As Refresh Token](actions/query-records-as-refresh-token.md) | read | Retrieves records from Instant as a user by refresh token. |
| [Query Records With Rule Params](actions/query-records-with-rule-params.md) | read | Retrieves records from Instant with rule parameters. |

### Room Presence

| Action | Operation | Description |
| --- | --- | --- |
| [Get Room Presence](actions/get-room-presence.md) | read | Retrieves room presence from Instant. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Sign Out Session by Refresh Token](actions/sign-out-session-by-refresh-token.md) | delete | Signs out an Instant session by refresh token. |
| [Verify Refresh Token](actions/verify-refresh-token.md) | read | Verifies an Instant refresh token. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Transact Steps](actions/batch-transact-steps.md) | update | Applies transaction steps to Instant records. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User by Email](actions/delete-user-by-email.md) | delete | Deletes a user from Instant by email. |
| [Delete User by ID](actions/delete-user-by-id.md) | delete | Deletes a user from Instant by ID. |
| [Delete User by Refresh Token](actions/delete-user-by-refresh-token.md) | delete | Deletes a user from Instant by refresh token. |
| [Get User by Email](actions/get-user-by-email.md) | read | Retrieves a user from Instant by email. |
| [Get User by ID](actions/get-user-by-id.md) | read | Retrieves a user from Instant by ID. |
| [Get User by Refresh Token](actions/get-user-by-refresh-token.md) | read | Retrieves a user from Instant by refresh token. |

### User Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refresh Token by Email](actions/create-refresh-token-by-email.md) | create | Creates a refresh token in Instant by email. |
| [Create Refresh Token by Email With Extra Fields](actions/create-refresh-token-by-email-with-extra-fields.md) | create | Creates a refresh token in Instant by email, setting extra fields on user creation. |
| [Create Refresh Token by User ID](actions/create-refresh-token-by-user-id.md) | create | Creates a refresh token in Instant by user ID. |
| [Create Refresh Token by User ID With Extra Fields](actions/create-refresh-token-by-user-id-with-extra-fields.md) | create | Creates a refresh token in Instant by ID, setting extra fields on creation. |
| [Sign Out User by Email](actions/sign-out-user-by-email.md) | delete | Signs out an Instant user by email. |
| [Sign Out User by ID](actions/sign-out-user-by-id.md) | delete | Signs out an Instant user by ID. |
| [Verify Magic Code](actions/verify-magic-code.md) | create | Verifies a magic code in Instant. |
| [Verify Magic Code With Extra Fields](actions/verify-magic-code-with-extra-fields.md) | create | Verifies a magic code in Instant, setting extra fields on user creation. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Instant. |

