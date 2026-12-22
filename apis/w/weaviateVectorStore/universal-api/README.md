# <img src="https://images.mindcloud.co/apps/icons/images-8_1775852878587.jpeg" alt="Weaviate Vector Store logo" width="28" height="28"> Weaviate Vector Store: Universal API

Manage Weaviate cluster health, collections, tenants, and vector objects through the cluster-specific REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/weaviateVectorStore/latest
- **Category:** IT Operations / Database
- **Actions:** 160
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://weaviate.io/
- **Vendor API docs:** https://docs.weaviate.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Cluster Meta](actions/get-cluster-meta.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/get-cluster-meta/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (160)

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Add a property to a collection](actions/add-a-property-to-a-collection.md) | create | Adds a property to a collection in Weaviate. |
| [Add Collection Property](actions/add-collection-property.md) | update | Adds a property to a collection in Weaviate. |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Weaviate. |
| [Delete a collection (and all associated data)](actions/delete-a-collection-and-all-associated-data.md) | delete | Deletes a collection (and all associated data) from Weaviate. |
| [Delete a collection's vector index.](actions/delete-a-collections-vector-index.md) | delete | Deletes a collection's vector index from Weaviate. |
| [Delete a property's inverted index](actions/delete-a-propertys-inverted-index.md) | delete | Deletes a property's inverted index from Weaviate. |
| [Delete Collection](actions/delete-collection.md) | delete | Deletes a collection (and all associated data) from Weaviate. |
| [Get a single collection](actions/get-a-single-collection.md) | read | Retrieves a single collection from Weaviate. |
| [Get Collection](actions/get-collection.md) | read | Retrieves a single collection from Weaviate. |
| [Get Collection Shards](actions/get-collection-shards.md) | read | Retrieves the shards status of a collection from Weaviate. |
| [Get the shards status of a collection](actions/get-the-shards-status-of-a-collection.md) | read | Retrieves the shards status of a collection from Weaviate. |
| [List Collections](actions/list-collections.md) | read | Retrieves all collection definitions from Weaviate. |
| [Delete a collection (and all associated data)](actions/schema-objects-delete.md) | delete | Deletes a collection (and all associated data) from Weaviate. |
| [Get a single collection](actions/schema-objects-get.md) | read | Retrieves a single collection from Weaviate. |
| [Add a property to a collection](actions/schema-objects-properties-add.md) | create | Adds a property to a collection in Weaviate. |
| [Delete a property's inverted index](actions/schema-objects-properties-delete.md) | delete | Deletes a property's inverted index from Weaviate. |
| [Tokenize text using a property's configuration](actions/schema-objects-properties-tokenize.md) | read | Tokenizes text using a property's configuration in Weaviate. |
| [Get the shards status of a collection](actions/schema-objects-shards-get.md) | read | Retrieves the shards status of a collection from Weaviate. |
| [Update a shard status](actions/schema-objects-shards-update.md) | update | Updates a shard status in Weaviate. |
| [Update collection definition](actions/schema-objects-update.md) | update | Updates collection definition in Weaviate. |
| [Delete a collection's vector index.](actions/schema-objects-vectors-delete.md) | delete | Deletes a collection's vector index from Weaviate. |
| [Tokenize text using a property's configuration](actions/tokenize-text-using-a-propertys-configuration.md) | read | Tokenizes text using a property's configuration in Weaviate. |
| [Update a shard status](actions/update-a-shard-status.md) | update | Updates a shard status in Weaviate. |
| [Update collection definition](actions/update-collection-definition.md) | update | Updates collection definition in Weaviate. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Check Cluster Live](actions/check-cluster-live.md) | read | Checks application liveness in Weaviate. |
| [Check Cluster Ready](actions/check-cluster-ready.md) | read | Checks application readiness in Weaviate. |
| [Get cluster statistics](actions/cluster-get-statistics.md) | read | Retrieves cluster statistics from Weaviate. |
| [Get Cluster Meta](actions/get-cluster-meta.md) | read | Retrieves instance metadata from Weaviate. |
| [Get Cluster Nodes](actions/get-cluster-nodes.md) | read | Retrieves node status from Weaviate. |
| [Get node status by collection](actions/get-node-status-by-collection.md) | read | Retrieves node status by collection from Weaviate. |
| [Get node status by collection](actions/nodes-get-class.md) | read | Retrieves node status by collection from Weaviate. |

### Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Get OIDC Configuration](actions/get-oidc-configuration.md) | read | Retrieves OIDC configuration from Weaviate. |
| [List Available Endpoints](actions/list-available-endpoints.md) | read | Retrieves available endpoints from Weaviate. |
| [Mcp.delete](actions/mcp-delete.md) | delete | Terminates an MCP session in Weaviate. |
| [Mcp.get](actions/mcp-get.md) | read | Opens an MCP event stream in Weaviate. |
| [Mcp.post](actions/mcp-post.md) | read | Handles MCP JSON-RPC requests in Weaviate. |

### Export Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel an export](actions/export-cancel.md) | delete | Cancels an export in Weaviate. |
| [Start a new export](actions/export-create.md) | create | Starts a new export in Weaviate. |
| [Get export status](actions/export-status.md) | read | Retrieves export status from Weaviate. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tenants](actions/add-tenants.md) | create | Creates a new tenant in Weaviate. |
| [Assign a role to a group](actions/assignroletogroup.md) | update | Assigns a role to a group in Weaviate. |
| [Create a new tenant](actions/create-a-new-tenant.md) | create | Creates a new tenant in Weaviate. |
| [Delete Tenants](actions/delete-tenants.md) | delete | Deletes tenants from Weaviate. |
| [Delete Tenants (Legacy Copy)](actions/delete-tenants-legacy-copy.md) | delete | Deletes tenants from Weaviate. |
| [Get a specific tenant](actions/get-a-specific-tenant.md) | read | Retrieves a specific tenant from Weaviate. |
| [Get the list of tenants](actions/get-the-list-of-tenants.md) | read | Retrieves the list of tenants from Weaviate. |
| [List all groups of a specific type](actions/getgroups.md) | read | Retrieves all groups of a specific type from Weaviate. |
| [List all groups of a specific type](actions/list-all-groups-of-a-specific-type.md) | read | Retrieves all groups of a specific type from Weaviate. |
| [List Tenants](actions/list-tenants.md) | read | Retrieves the list of tenants from Weaviate. |
| [Revoke a role from a group](actions/revokerolefromgroup.md) | update | Revokes a role from a group in Weaviate. |
| [Create a new tenant](actions/tenants-create.md) | create | Creates a new tenant in Weaviate. |
| [Delete tenants](actions/tenants-delete.md) | delete | Deletes tenants from Weaviate. |
| [Get the list of tenants](actions/tenants-get.md) | read | Retrieves the list of tenants from Weaviate. |
| [Get a specific tenant](actions/tenants-get-one.md) | read | Retrieves a specific tenant from Weaviate. |
| [Update a tenant](actions/tenants-update.md) | update | Updates a tenant in Weaviate. |
| [Update a tenant](actions/update-a-tenant.md) | update | Updates a tenant in Weaviate. |
| [Update Tenants](actions/update-tenants.md) | update | Updates a tenant in Weaviate. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Add an object reference](actions/add-an-object-reference.md) | create | Adds an object reference in Weaviate. |
| [Add an Object Reference with Class Name (Legacy Copy)](actions/add-an-object-reference-with-class-name-legacy-copy.md) | create | Adds an object reference in Weaviate. |
| [Add References Batch](actions/add-references-batch.md) | update | Creates cross-references in bulk in Weaviate. |
| [Create Object](actions/create-object.md) | create | Creates an object in Weaviate. |
| [Create Objects Batch](actions/create-objects-batch.md) | create | Creates objects in batch in Weaviate. |
| [Delete an object](actions/delete-an-object.md) | delete | Deletes an object from Weaviate. |
| [Delete an object reference](actions/delete-an-object-reference.md) | delete | Deletes an object reference from Weaviate. |
| [Delete an Object Reference with Class Name (Legacy Copy)](actions/delete-an-object-reference-with-class-name-legacy-copy.md) | delete | Deletes an object reference from Weaviate. |
| [Delete Object](actions/delete-object.md) | delete | Deletes an object from Weaviate. |
| [Delete Objects By Filter](actions/delete-objects-by-filter.md) | delete | Deletes objects in batch from Weaviate. |
| [Get an object](actions/get-an-object.md) | read | Retrieves an object from Weaviate. |
| [Get Object](actions/get-object.md) | read | Retrieves an object from Weaviate. |
| [List Objects](actions/list-objects.md) | read | Retrieves objects from Weaviate. |
| [Delete an object](actions/objects-class-delete.md) | delete | Deletes an object from Weaviate. |
| [Get an object](actions/objects-class-get.md) | read | Retrieves an object from Weaviate. |
| [Patch an object](actions/objects-class-patch.md) | update | Patches an object in Weaviate. |
| [Replace an object](actions/objects-class-put.md) | update | Replaces an object in Weaviate. |
| [Add an object reference](actions/objects-class-references-create.md) | create | Adds an object reference in Weaviate. |
| [Delete an object reference](actions/objects-class-references-delete.md) | delete | Deletes an object reference from Weaviate. |
| [Replace object references](actions/objects-class-references-put.md) | update | Replaces object references in Weaviate. |
| [Delete an object](actions/objects-delete.md) | delete | Deletes an object from Weaviate. |
| [Get an object](actions/objects-get.md) | read | Retrieves an object from Weaviate. |
| [Patch an object](actions/objects-patch.md) | update | Patches an object in Weaviate. |
| [Add an object reference](actions/objects-references-create.md) | create | Adds an object reference in Weaviate. |
| [Delete an object reference](actions/objects-references-delete.md) | delete | Deletes an object reference from Weaviate. |
| [Replace object references](actions/objects-references-update.md) | update | Replaces object references in Weaviate. |
| [Update an object](actions/objects-update.md) | update | Updates an object in Weaviate. |
| [Validate an object](actions/objects-validate.md) | read | Validates an object in Weaviate. |
| [Patch an object](actions/patch-an-object.md) | update | Patches an object in Weaviate. |
| [Replace an object](actions/replace-an-object.md) | update | Replaces an object in Weaviate. |
| [Replace Object](actions/replace-object.md) | update | Updates an object in Weaviate. |
| [Replace object references](actions/replace-object-references.md) | update | Replaces object references in Weaviate. |
| [Replace Object References with Class Name (Legacy Copy)](actions/replace-object-references-with-class-name-legacy-copy.md) | update | Replaces object references in Weaviate. |
| [Update Object](actions/update-object.md) | update | Patches an object in Weaviate. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel a backup](actions/backups-cancel.md) | delete | Cancels a backup in Weaviate. |
| [Create a backup](actions/backups-create.md) | create | Creates a backup in Weaviate. |
| [Get backup creation status](actions/backups-create-status.md) | read | Retrieves backup creation status from Weaviate. |
| [List all created backups](actions/backups-list.md) | read | Retrieves all created backups from Weaviate. |
| [Restore from a backup](actions/backups-restore.md) | create | Restores from a backup in Weaviate. |
| [Cancel a backup restoration](actions/backups-restore-cancel.md) | delete | Cancels a backup restoration in Weaviate. |
| [Get backup restoration status](actions/backups-restore-status.md) | read | Retrieves backup restoration status from Weaviate. |
| [Get classification status](actions/classifications-get.md) | read | Retrieves classification status from Weaviate. |
| [Start a classification](actions/classifications-post.md) | create | Starts a classification in Weaviate. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new alias](actions/aliases-create.md) | create | Creates a new alias in Weaviate. |
| [Delete an alias](actions/aliases-delete.md) | delete | Deletes an alias from Weaviate. |
| [List aliases](actions/aliases-get.md) | read | Retrieves aliases from Weaviate. |
| [Get an alias](actions/aliases-get-alias.md) | read | Retrieves an alias from Weaviate. |
| [Update an alias](actions/aliases-update.md) | update | Updates an alias in Weaviate. |
| [Delete an alias](actions/delete-an-alias.md) | delete | Deletes an alias from Weaviate. |
| [Get an alias](actions/get-an-alias.md) | read | Retrieves an alias from Weaviate. |
| [Update an alias](actions/update-an-alias.md) | update | Updates an alias in Weaviate. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Perform batched GraphQL queries](actions/graphql-batch.md) | read | Runs batched GraphQL queries in Weaviate. |
| [Run GraphQL Query](actions/run-graph-ql-query.md) | read | Runs a GraphQL query in Weaviate. |
| [Tokenize text](actions/tokenize.md) | read | Tokenizes text in Weaviate. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Add permissions to a role](actions/add-permissions-to-a-role.md) | create | Adds permissions to a role in Weaviate. |
| [Add permissions to a role](actions/addpermissions.md) | update | Adds permissions to a role in Weaviate. |
| [Create new role](actions/createrole.md) | create | Creates a new role in Weaviate. |
| [Delete a role](actions/deleterole.md) | delete | Deletes a role from Weaviate. |
| [Get groups that have a specific role assigned](actions/get-groups-that-have-a-specific-role-assigned.md) | read | Retrieves groups that have a specific role assigned from Weaviate. |
| [Get roles assigned to a specific group](actions/get-roles-assigned-to-a-specific-group.md) | read | Retrieves roles assigned to a specific group from Weaviate. |
| [Get roles assigned to a user](actions/get-roles-assigned-to-a-user.md) | read | Retrieves roles assigned to a user from Weaviate. |
| [Get Roles Assigned to a User (Legacy Copy)](actions/get-roles-assigned-to-a-user-legacy-copy.md) | read | Retrieves roles assigned to a user from Weaviate. |
| [Get users assigned to a role](actions/get-users-assigned-to-a-role.md) | read | Retrieves users assigned to a role from Weaviate. |
| [Get Users Assigned to a Role (Legacy Copy)](actions/get-users-assigned-to-a-role-legacy-copy.md) | read | Retrieves users assigned to a role from Weaviate. |
| [Get groups that have a specific role assigned](actions/getgroupsforrole.md) | read | Retrieves groups that have a specific role assigned from Weaviate. |
| [Get a role](actions/getrole.md) | read | Retrieves a role from Weaviate. |
| [Get all roles](actions/getroles.md) | read | Retrieves all roles from Weaviate. |
| [Get roles assigned to a specific group](actions/getrolesforgroup.md) | read | Retrieves roles assigned to a specific group from Weaviate. |
| [Get roles assigned to a user](actions/getrolesforuser.md) | read | Retrieves roles assigned to a user from Weaviate. |
| [Get roles assigned to a user](actions/getrolesforuserdeprecated.md) | read | Retrieves roles assigned to a user from Weaviate. |
| [Get users assigned to a role](actions/getusersforrole.md) | read | Retrieves users assigned to a role from Weaviate. |
| [Get users assigned to a role](actions/getusersforroledeprecated.md) | read | Retrieves users assigned to a role from Weaviate. |
| [Check whether a role possesses a permission](actions/haspermission.md) | read | Checks whether a role possesses a permission in Weaviate. |
| [Remove permissions from a role](actions/remove-permissions-from-a-role.md) | create | Removes permissions from a role in Weaviate. |
| [Remove permissions from a role](actions/removepermissions.md) | update | Removes permissions from a role in Weaviate. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Apply replication scaling plan](actions/applyreplicationscaleplan.md) | update | Applies replication scaling plan in Weaviate. |
| [Cancel a replication operation](actions/cancelreplication.md) | update | Cancels a replication operation in Weaviate. |
| [Delete all replication operations](actions/deleteallreplications.md) | delete | Deletes all replication operations from Weaviate. |
| [Delete a replication operation](actions/deletereplication.md) | delete | Deletes a replication operation from Weaviate. |
| [Lists all distributed tasks in the cluster](actions/distributedtasks-get.md) | read | Lists all distributed tasks in the cluster in Weaviate. |
| [Force delete replication operations](actions/forcedeletereplications.md) | create | Force deletes replication operations in Weaviate. |
| [Get sharding state](actions/getcollectionshardingstate.md) | read | Retrieves sharding state from Weaviate. |
| [Get replication scale plan](actions/getreplicationscaleplan.md) | read | Retrieves replication scale plan from Weaviate. |
| [List replication operations](actions/listreplication.md) | read | Retrieves replication operations from Weaviate. |
| [Initiate a replica movement](actions/replicate.md) | create | Initiates a replica movement in Weaviate. |
| [Retrieve a replication operation](actions/replicationdetails.md) | read | Retrieve a replication operation in Weaviate. |
| [Retrieve a replication operation](actions/retrieve-a-replication-operation.md) | read | Retrieve a replication operation in Weaviate. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Activate a user](actions/activate-a-user.md) | update | Activates a user in Weaviate. |
| [Activate a user](actions/activateuser.md) | update | Activates a user in Weaviate. |
| [Assign a role to a user](actions/assignroletouser.md) | update | Assigns a role to a user in Weaviate. |
| [Create a new user](actions/create-a-new-user.md) | create | Creates a new user in Weaviate. |
| [Create a new user](actions/createuser.md) | create | Creates a new user in Weaviate. |
| [Deactivate a user](actions/deactivate-a-user.md) | update | Deactivates a user in Weaviate. |
| [Deactivate a user](actions/deactivateuser.md) | update | Deactivates a user in Weaviate. |
| [Delete a user](actions/delete-a-user.md) | delete | Deletes a user from Weaviate. |
| [Delete a user](actions/deleteuser.md) | delete | Deletes a user from Weaviate. |
| [Get User Info (Lowercase User ID)](actions/get-user-info-lowercase-user-id.md) | read | Retrieves user info from Weaviate. |
| [Get current user info](actions/getowninfo.md) | read | Retrieves current user info from Weaviate. |
| [Get user info](actions/getuserinfo.md) | read | Retrieves user info from Weaviate. |
| [List all users](actions/listallusers.md) | read | Retrieves all users from Weaviate. |
| [Revoke a role from a user](actions/revokerolefromuser.md) | update | Revokes a role from a user in Weaviate. |
| [Rotate API key of a user](actions/rotate-api-key-of-a-user.md) | update | Rotates API key of a user in Weaviate. |
| [Rotate API key of a user](actions/rotateuserapikey.md) | update | Rotates API key of a user in Weaviate. |

