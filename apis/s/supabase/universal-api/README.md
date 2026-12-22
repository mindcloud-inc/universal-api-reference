# <img src="https://images.mindcloud.co/apps/icons/supabase_1775584402527.png" alt="Supabase logo" width="28" height="28"> Supabase: Universal API

Supabase: Query Postgres data, manage auth users, and manage storage buckets and objects.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/supabase/latest
- **Category:** IT Operations / Database
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://supabase.com
- **Vendor API docs:** https://supabase.com/docs/reference/javascript

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Buckets](actions/list-buckets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supabase/actions/list-buckets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Audit Logs](actions/list-audit-logs.md) | read |  |

### Auth Link

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Email Link](actions/generate-email-link.md) | create | Generates a Supabase Auth email action link. |

### Bucket

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bucket](actions/create-bucket.md) | create | Creates a storage bucket in your Supabase project. |
| [Delete Bucket](actions/delete-bucket.md) | delete | Deletes a storage bucket from your Supabase project. |
| [Empty Bucket](actions/empty-bucket.md) | update | Deletes all objects from a Supabase storage bucket. |
| [Get Bucket](actions/get-bucket.md) | read | Retrieves a storage bucket from your Supabase project. |
| [List Buckets](actions/list-buckets.md) | read | Retrieves storage buckets from your Supabase project. |
| [Update Bucket](actions/update-bucket.md) | update | Updates a storage bucket in your Supabase project. |

### Mfa Factor

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User MFA Factor](actions/delete-user-mfa-factor.md) | delete | Deletes a user's MFA factor from Supabase Auth. |
| [List User MFA Factors](actions/list-user-mfa-factors.md) | read | Retrieves a user's MFA factors from Supabase Auth. |
| [Update User MFA Factor](actions/update-user-mfa-factor.md) | update |  |

### Object

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Object](actions/copy-object.md) | create | Copies an object between paths in Supabase storage. |
| [Delete Object](actions/delete-object.md) | delete | Deletes an object from a Supabase storage bucket. |
| [Delete Objects](actions/delete-objects.md) | delete | Deletes multiple objects from a Supabase storage bucket. |
| [Get Object](actions/get-object.md) | read | Retrieves an object from a Supabase storage bucket. |
| [Get Object Info](actions/get-object-info.md) | read | Retrieves object details from a Supabase storage bucket. |
| [Get Public Object](actions/get-public-object.md) | read | Retrieves the public URL for a Supabase object. |
| [List Objects](actions/list-objects.md) | read | Retrieves objects from a Supabase storage bucket. |
| [Move Object](actions/move-object.md) | update | Moves an object between paths in Supabase storage. |
| [Update Object](actions/update-object.md) | update | Replaces an object in a Supabase storage bucket. |
| [Upload Object](actions/upload-object.md) | create | Uploads an object to a Supabase storage bucket. |
| [Upload Via Signed URL](actions/upload-via-signed-url.md) | update | Uploads an object to Supabase using a signed URL. |

### Row

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Rows](actions/delete-rows.md) | delete | Deletes rows from a Supabase table. |
| [Get Single Row](actions/get-single-row.md) | read | Retrieves a single row from a Supabase table. |
| [Insert Row](actions/insert-row.md) | create | Creates a row in a Supabase table. |
| [Insert Rows (Bulk)](actions/insert-rows-bulk.md) | create | Creates multiple rows in a Supabase table. |
| [List Rows](actions/list-rows.md) | read | Retrieves rows from a table in Supabase. |
| [Update Rows](actions/update-rows.md) | update | Updates rows in a Supabase table. |
| [Upsert Rows](actions/upsert-rows.md) | update | Creates or updates rows in a Supabase table. |

### Rpc Function

| Action | Operation | Description |
| --- | --- | --- |
| [Invoke RPC (Read)](actions/invoke-rpc-read.md) | read | Invokes a read-only RPC function in Supabase. |
| [Invoke RPC (Write)](actions/invoke-rpc-write.md) | update | Invokes a mutating RPC function in Supabase. |

### Signed Upload Url

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signed Upload URL](actions/create-signed-upload-url.md) | create | Creates a signed upload URL for a Supabase object. |

### Signed Url

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signed Download URL](actions/create-signed-download-url.md) | create | Creates a signed download URL for a Supabase object. |
| [Create Signed Download URLs](actions/create-signed-download-urls.md) | create | Creates signed download URLs for Supabase objects. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from Supabase Auth. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Supabase Auth. |
| [Invite User](actions/invite-user.md) | create | Invites a user to Supabase Auth by email. |
| [List Users](actions/list-users.md) | read | Retrieves users from Supabase Auth administration. |
| [Update User](actions/update-user.md) | update | Updates a user in Supabase Auth. |

