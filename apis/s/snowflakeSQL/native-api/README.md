# Snowflake: Native API Reference

A consolidated summary of Snowflake's API configuration and 2 documented operations, with links to official documentation.

- **Official docs:** https://docs.snowflake.com/en/developer-guide/snowflake-rest-api/reference
- **API base URL:** `https://{account}.snowflakecomputing.com/`

## Authentication

### OAuth 2.0

### Credentials

- **Account:** `account` · required · Your account name (i.e. the first part of your snowflake instance URL). `https://<account_name>.snowflakecomputing.com`
- **Client ID:** `clientID` · required · When creating your client id and secret, you will need to set the redirect URI to: `https://api.mindcloud.co/v1/oauth/snowflakeSQL/callback`

For more information on how to get your client id and secret, see [here](https://docs.snowflake.com/en/user-guide/oauth-custom).
- **Client Secret:** `clientSecret` · required · When creating your client id and secret, you will need to set the redirect URI to: `https://api.mindcloud.co/v1/oauth/snowflakeSQL/callback`

For more information on how to get your client id and secret, see [here](https://docs.snowflake.com/en/user-guide/oauth-custom).
- **Scope:** `scope` · optional · (optional) The role you will execute statements with. Used to limit the access token to a single role that the user can consent to for the session. Only one session role scope can be specified. If this scope is left blank, then the default role for the user is used instead. To see the list of [roles](https://docs.snowflake.com/en/sql-reference/sql/show-roles), run `SHOW ROLES` in Snowflake.
- **MFA Token:** `mfaToken` · optional · (optional) If MFA is enabled on your account, you will need to provide the MFA token from the Duo app. For details, see [Use an MFA passcode](https://docs.snowflake.com/en/user-guide/ui-snowsight-profile#label-snowsight-set-up-mfa)

Register an OAuth application with the provider to obtain client credentials and configure its redirect URI.

1. Send the user to https://{{credentials.account}}.snowflakecomputing.com/oauth/authorize to approve access.
2. Exchange the returned authorization code with a POST request to https://{{credentials.account}}.snowflakecomputing.com/oauth/token-request.
3. Send the resulting access token as `Authorization: Bearer <accessToken>` on API requests.

Requested scopes: `{{credentials.scope}}`.

Refresh expired access tokens with a POST request to https://{{credentials.account}}.snowflakecomputing.com/oauth/token-request.

[Official authentication documentation](https://docs.snowflake.com/en/user-guide/oauth-custom)

## API conventions

Request bodies use JSON.

Shared headers:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json; charset=utf-8` |

## Endpoints (2 documented)

| Operation | Method & path | Vendor docs |
| --- | --- | --- |
| [Execute SQL Statement](actions/execute-sql-statement.md) | `POST api/v2/statements` | [docs](https://docs.snowflake.com/en/developer-guide/sql-api/reference#label-sql-api-reference-post-statements) |
| [Execute SQL Statement With Pagination](actions/execute-sql-statement-with-pagination.md) | `GET api/v2/statements/:statementHandle` | [docs](https://docs.snowflake.com/en/developer-guide/sql-api/reference#label-sql-api-reference-post-statements) |
