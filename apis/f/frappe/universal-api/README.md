# <img src="https://images.mindcloud.co/apps/icons/frappe_1776258325980.png" alt="Frappe logo" width="28" height="28"> Frappe: Universal API

Connect to Frappe sites to manage DocTypes, documents, file uploads, and whitelisted method calls through the official REST and RPC APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/frappe/latest
- **Category:** Commerce / ERP
- **Actions:** 46
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://frappe.io/framework
- **Vendor API docs:** https://docs.frappe.io/framework/user/en/guides/integration/rest_api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Logged User](actions/get-logged-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frappe/actions/get-logged-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (46)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File V1](actions/upload-file-v1.md) | create | Uploads a file to Frappe. |
| [Upload File V1 Alias](actions/upload-file-v1-alias.md) | create | Uploads a file to Frappe. |
| [Upload File V2](actions/upload-file-v2.md) | create | Uploads a file to Frappe. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Login V1](actions/login-v1.md) | create | Logs in a user to Frappe. |
| [Login V1 Alias](actions/login-v1-alias.md) | create | Logs in a user to Frappe. |
| [Login V2](actions/login-v2.md) | create | Logs in a user to Frappe. |
| [Logout V1](actions/logout-v1.md) | delete | Logs out the current Frappe user. |
| [Logout V1 Alias](actions/logout-v1-alias.md) | delete | Logs out the current Frappe user. |
| [Logout V2](actions/logout-v2.md) | delete | Logs out the current Frappe user. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment To Document V2](actions/add-comment-to-document-v2.md) | update | Adds a comment to a Frappe document. |
| [Call DocType Controller Method V2 (GET)](actions/call-doctype-controller-method-v2-get.md) | read | Calls a Frappe DocType controller method with GET. |
| [Call DocType Controller Method V2 (POST)](actions/call-doctype-controller-method-v2-post.md) | create | Calls a Frappe DocType controller method with POST. |
| [Call Whitelisted Method V1 Alias (GET)](actions/call-whitelisted-method-v1-alias-get.md) | read | Calls a whitelisted Frappe method with GET. |
| [Call Whitelisted Method V1 Alias (POST)](actions/call-whitelisted-method-v1-alias-post.md) | create | Calls a whitelisted Frappe method with POST. |
| [Call Whitelisted Method V1 (GET)](actions/call-whitelisted-method-v1-get.md) | read | Calls a whitelisted Frappe method with GET. |
| [Call Whitelisted Method V1 (POST)](actions/call-whitelisted-method-v1-post.md) | create | Calls a whitelisted Frappe method with POST. |
| [Call Whitelisted Method V2 (GET)](actions/call-whitelisted-method-v2-get.md) | read | Calls a whitelisted Frappe method with GET. |
| [Call Whitelisted Method V2 (POST)](actions/call-whitelisted-method-v2-post.md) | create | Calls a whitelisted Frappe method with POST. |
| [Cancel Document V2](actions/cancel-document-v2.md) | update | Cancels a document in a Frappe DocType. |
| [Copy Document V2](actions/copy-document-v2.md) | read | Retrieves a clean copy of a Frappe document. |
| [Create Document V1](actions/create-document-v1.md) | create | Creates a new document in a Frappe DocType. |
| [Create Document V1 Alias](actions/create-document-v1-alias.md) | create | Creates a new document in a Frappe DocType. |
| [Create Document V2](actions/create-document-v2.md) | create | Creates a new document in a Frappe DocType. |
| [Delete Document V1](actions/delete-document-v1.md) | delete | Deletes a document from a Frappe DocType. |
| [Delete Document V1 Alias](actions/delete-document-v1-alias.md) | delete | Deletes a document from a Frappe DocType. |
| [Delete Document V2](actions/delete-document-v2.md) | delete | Deletes a document from a Frappe DocType. |
| [Get DocType Count V2](actions/get-doctype-count-v2.md) | read | Retrieves the document count for a Frappe DocType. |
| [Get DocType Metadata V2](actions/get-doctype-metadata-v2.md) | read | Retrieves metadata for a Frappe DocType. |
| [Get Document V1](actions/get-document-v1.md) | read | Retrieves a document from a Frappe DocType. |
| [Get Document V1 Alias](actions/get-document-v1-alias.md) | read | Retrieves a document from a Frappe DocType. |
| [Get Document V2](actions/get-document-v2.md) | read | Retrieves a document from a Frappe DocType. |
| [List Documents V1](actions/list-documents-v1.md) | read | Lists documents from a Frappe DocType. |
| [List Documents V1 Alias](actions/list-documents-v1-alias.md) | read | Lists documents from a Frappe DocType. |
| [List Documents V2](actions/list-documents-v2.md) | read | Lists documents from a Frappe DocType. |
| [Patch Document V2](actions/patch-document-v2.md) | update | Updates a document in Frappe with PATCH. |
| [Ping Site V2](actions/ping-site-v2.md) | read | Checks the status of a Frappe site. |
| [Put Document V2](actions/put-document-v2.md) | update | Updates a document in Frappe with PUT. |
| [Rename Document V2](actions/rename-document-v2.md) | update | Renames a document in a Frappe DocType. |
| [Run Doc Method RPC V2](actions/run-doc-method-rpc-v2.md) | update | Runs a whitelisted method on a Frappe document. |
| [Run Document Method V2 (GET)](actions/run-document-method-v2-get.md) | read | Runs a method on a Frappe document with GET. |
| [Run Document Method V2 (POST)](actions/run-document-method-v2-post.md) | update | Runs a method on a Frappe document with POST. |
| [Submit Document V2](actions/submit-document-v2.md) | update | Submits a document in a Frappe DocType. |
| [Update Document V1](actions/update-document-v1.md) | update | Updates a document in a Frappe DocType. |
| [Update Document V1 Alias](actions/update-document-v1-alias.md) | update | Updates a document in a Frappe DocType. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Logged User](actions/get-logged-user.md) | read | Retrieves the logged-in user from Frappe. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Logged User V1 Alias](actions/get-logged-user-v1-alias.md) | read | Retrieves the logged-in user from Frappe. |

