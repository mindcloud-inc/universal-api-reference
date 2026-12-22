# <img src="https://images.mindcloud.co/apps/icons/backendless_1775050669662.png" alt="Backendless logo" width="28" height="28"> Backendless: Universal API

Backendless is a backend-as-a-service platform for user management, data storage, file storage, caching, and atomic counters.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/backendless/latest
- **Category:** IT Operations / Database
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://backendless.com
- **Vendor API docs:** https://backendless.com/docs/rest/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Root Directory](actions/list-root-directory.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/backendless/actions/list-root-directory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Cache

| Action | Operation | Description |
| --- | --- | --- |
| [Check Cache Key](actions/check-cache-key.md) | read | Checks whether a cache key exists in Backendless. |
| [Delete Cache Value](actions/delete-cache-value.md) | delete | Deletes an existing cache value from Backendless. |
| [Extend Cache TTL](actions/extend-cache-ttl.md) | update | Extends a cache value TTL in Backendless. |
| [Get Cache Value](actions/get-cache-value.md) | read | Retrieves a cache value from Backendless. |
| [Put Cache Value](actions/put-cache-value.md) | create | Stores a cache value in Backendless. |

### Counters

| Action | Operation | Description |
| --- | --- | --- |
| [Compare And Set Counter](actions/compare-and-set-counter.md) | update | Updates a counter conditionally in Backendless. |
| [Decrement Counter](actions/decrement-counter.md) | update | Decrements a counter in Backendless. |
| [Get Counter Value](actions/get-counter-value.md) | read | Retrieves a counter value from Backendless. |
| [Increment Counter](actions/increment-counter.md) | update | Increments a counter in Backendless. |
| [List Counters](actions/list-counters.md) | read | Retrieves counters from Backendless by name pattern. |

### Data

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Data Objects](actions/bulk-create-data-objects.md) | create | Creates multiple data objects in Backendless. |
| [Bulk Delete Data Objects](actions/bulk-delete-data-objects.md) | delete | Deletes multiple data objects from Backendless. |
| [Bulk Update Data Objects](actions/bulk-update-data-objects.md) | update | Updates multiple data objects in Backendless. |
| [Count Data Objects](actions/count-data-objects.md) | read | Retrieves a data object count from Backendless. |
| [Create Data Object](actions/create-data-object.md) | create | Creates a new data object in Backendless. |
| [Delete Data Object](actions/delete-data-object.md) | delete | Deletes an existing data object from Backendless. |
| [Get Data Object](actions/get-data-object.md) | read | Retrieves a data object from Backendless. |
| [Get First Data Object](actions/get-first-data-object.md) | read | Retrieves the first data object from Backendless. |
| [Get Last Data Object](actions/get-last-data-object.md) | read | Retrieves the last data object from Backendless. |
| [List Data Objects](actions/list-data-objects.md) | read | Retrieves data objects from Backendless. |
| [Update Data Object](actions/update-data-object.md) | update | Updates an existing data object in Backendless. |
| [Upsert Data Object](actions/upsert-data-object.md) | update | Creates or updates a data object in Backendless. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Append File](actions/append-file.md) | update | Appends content to a file in Backendless. |
| [Copy File Or Folder](actions/copy-file-or-folder.md) | create | Copies a file or folder in Backendless. |
| [Count Directory Items](actions/count-directory-items.md) | read | Retrieves the item count for a Backendless directory. |
| [Create Directory](actions/create-directory.md) | create | Creates a new directory in Backendless. |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Backendless. |
| [List Directory](actions/list-directory.md) | read | Retrieves a directory listing from Backendless. |
| [List Root Directory](actions/list-root-directory.md) | read | Retrieves the root directory listing from Backendless. |
| [Move File Or Folder](actions/move-file-or-folder.md) | update | Moves a file or folder in Backendless. |
| [Rename File Or Folder](actions/rename-file-or-folder.md) | update | Renames a file or folder in Backendless. |
| [Save Binary File](actions/save-binary-file.md) | create | Saves a binary file to Backendless. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Backendless. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Login User](actions/login-user.md) | read | Logs a user into Backendless. |
| [Logout User](actions/logout-user.md) | read | Logs out the current Backendless user. |
| [Register User](actions/register-user.md) | create | Registers a new user in Backendless. |
| [Restore User Password](actions/restore-user-password.md) | read | Starts password recovery for a Backendless user. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Backendless. |
| [Validate User Login](actions/validate-user-login.md) | read |  |
| [Validate User Token](actions/validate-user-token.md) | read | Validates a user token in Backendless. |

