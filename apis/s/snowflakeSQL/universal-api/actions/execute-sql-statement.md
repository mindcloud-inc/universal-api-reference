# Snowflake: Execute SQL Statement

Submit an SQL statement for execution.

```
POST https://connect.mindcloud.co/v2/universal/apps/snowflakeSQL/actions/execute-sql-statement/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Snowflake `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snowflakeSQL/actions/execute-sql-statement/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snowflakeSQL/actions/execute-sql-statement/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `statement` | string | no | SQL statement to execute. See [Limitations of the SQL API](https://docs.snowflake.com/en/developer-guide/sql-api/intro.html#label-sql-api-limitations) for the lists of statements that are supported and not supported. |
| `database` | string | no | (Optional) Database in which the statement should be executed. The value in this field is case-sensitive. If you omit this field, the SQL API uses the database from the value of the `DEFAULT_NAMESPACE` property of the user. |
| `warehouse` | string | no | (Optional) Warehouse to use when executing the statement. The value in this field is case-sensitive. If you omit this field, the SQL API uses the value of the `DEFAULT_WAREHOUSE` property of the user. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `async` | boolean | no | (Optional) Set to `true` to execute the statement asynchronously and return the statement handle. - If the parameter is not specified or is set to false, a statement is executed and the results are returned if the execution is completed in 45 seconds. - If the statement execution takes longer to complete, the statement handle is returned. |
| `nullable` | boolean | no | (Optional) Set to `false` to return a SQL NULL value as the string "null", rather than as the value `null`. |
| `bindings` | object | no | (Optional) Values of [bind variables](https://docs.snowflake.com/en/developer-guide/sql-api/submitting-requests.html#label-sql-api-bind-variables) in the SQL statement. When executing the statement, Snowflake replaces placeholders (`?` and `:name`) in the statement with the provided values. Example: `{"1":{"type":"FIXED","value":"123"},"2":{"type":"TEXT","value":"teststring"}}` |
| `parameters` | object | no | (Optional) Session [parameters](https://docs.snowflake.com/en/sql-reference/parameters) that you want to set for this request. |
| `timeout` | number | no | (Optional) Timeout in seconds for statement execution. To set the timeout to the maximum value (604800 seconds), set timeout to `0`. Default: `0`. |
| `schema` | string | no | (Optional) Schema in which the statement should be executed. The value in this field is case-sensitive. If you omit this field, the SQL API uses the schema from the value of the `DEFAULT_NAMESPACE` property of the user. Example: `TESTSCHEMA`. |
| `role` | string | no | (Optional) Role to use when executing the statement. The value in this field is case-sensitive. If you omit this field, the SQL API uses the value of the `DEFAULT_ROLE` property of the user. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Snowflake API returns.

## Native endpoint

Through the native Snowflake API, this operation is `POST api/v2/statements` (base URL `https://{{credentials.account}}.snowflakecomputing.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/execute-sql-statement.md) for the provider-specific parameters and requirements.

