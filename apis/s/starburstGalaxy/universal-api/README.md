# <img src="https://images.mindcloud.co/apps/icons/starburst-logo-300x470-x_1776801840321.png" alt="Starburst Galaxy logo" width="28" height="28"> Starburst Galaxy: Universal API

Starburst Galaxy is a fully managed data lakehouse and analytics platform built on Trino. This wrapper exposes the Starburst Galaxy Public API for clusters, users, roles, catalogs, tags, service accounts, data products, and data quality summaries.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/starburstGalaxy/latest
- **Category:** Business Intelligence / Data Warehouse
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.starburst.io/starburst-galaxy/
- **Vendor API docs:** https://docs.starburst.io/starburst-galaxy/developer-tools/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List clusters](actions/list-clusters.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/list-clusters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Catalog

| Action | Operation | Description |
| --- | --- | --- |
| [Get BigQuery catalog](actions/get-big-query-catalog.md) | read |  |
| [Get Cassandra catalog](actions/get-cassandra-catalog.md) | read |  |
| [Get GCS catalog](actions/get-gcs-catalog.md) | read |  |
| [Get MongoDB catalog](actions/get-mongo-db-catalog.md) | read |  |
| [Get MySQL catalog](actions/get-my-sql-catalog.md) | read |  |
| [Get OpenSearch catalog](actions/get-open-search-catalog.md) | read |  |
| [Get PostgreSQL catalog](actions/get-postgresql-catalog.md) | read |  |
| [Get Redshift catalog](actions/get-redshift-catalog.md) | read |  |
| [Get S3 catalog](actions/get-s3-catalog.md) | read |  |
| [Get Snowflake catalog](actions/get-snowflake-catalog.md) | read |  |
| [Get SQL Server catalog](actions/get-sql-server-catalog.md) | read |  |
| [List BigQuery catalogs](actions/list-big-query-catalogs.md) | read |  |
| [List Cassandra catalogs](actions/list-cassandra-catalogs.md) | read |  |
| [List catalogs](actions/list-catalogs.md) | read |  |
| [List GCS catalogs](actions/list-gcs-catalogs.md) | read |  |
| [List MongoDB catalogs](actions/list-mongo-db-catalogs.md) | read |  |
| [List MySQL catalogs](actions/list-my-sql-catalogs.md) | read |  |
| [List OpenSearch catalogs](actions/list-open-search-catalogs.md) | read |  |
| [List PostgreSQL catalogs](actions/list-postgresql-catalogs.md) | read |  |
| [List Redshift catalogs](actions/list-redshift-catalogs.md) | read |  |
| [List S3 catalogs](actions/list-s3-catalogs.md) | read |  |
| [List Snowflake catalogs](actions/list-snowflake-catalogs.md) | read |  |
| [List SQL Server catalogs](actions/list-sql-server-catalogs.md) | read |  |

### Cluster

| Action | Operation | Description |
| --- | --- | --- |
| [Get cluster](actions/get-cluster.md) | read |  |
| [List clusters](actions/list-clusters.md) | read |  |

### Data Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get data product](actions/get-data-product.md) | read |  |
| [List data products](actions/list-data-products.md) | read |  |

### Data Quality Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get data quality summary](actions/get-data-quality-summary.md) | read |  |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Get role](actions/get-role.md) | read |  |
| [List roles](actions/list-roles.md) | read |  |

### Role Grant

| Action | Operation | Description |
| --- | --- | --- |
| [List role grants](actions/list-role-grants.md) | read |  |

### Role Privilege

| Action | Operation | Description |
| --- | --- | --- |
| [List role privileges](actions/list-role-privileges.md) | read |  |

### Schema Discovery

| Action | Operation | Description |
| --- | --- | --- |
| [Get schema discovery](actions/get-schema-discovery.md) | read |  |
| [List catalog schema discoveries](actions/list-catalog-schema-discoveries.md) | read |  |

### Service Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get service account](actions/get-service-account.md) | read |  |
| [List service accounts](actions/list-service-accounts.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get tag](actions/get-tag.md) | read |  |
| [List tags](actions/list-tags.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get user](actions/get-user.md) | read |  |
| [List users](actions/list-users.md) | read |  |

