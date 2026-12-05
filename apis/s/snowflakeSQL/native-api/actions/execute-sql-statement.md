# Execute SQL Statement with Snowflake

Submit an SQL statement for execution.

## Endpoint

- **Method:** `POST`
- **Path:** `api/v2/statements`
- **Base URL:** `https://{account}.snowflakecomputing.com/`
- **Official documentation:** [Execute SQL Statement](https://docs.snowflake.com/en/developer-guide/sql-api/reference#label-sql-api-reference-post-statements)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `async` | query | `boolean` | no | (Optional) Set to `true` to execute the statement asynchronously and return the statement handle.  - If the parameter is not specified or is set to false, a statement is executed and the results are returned if the execution is completed in 45 seconds. - If the statement execution takes longer to complete, the statement handle is returned. |
| `nullable` | query | `boolean` | no | (Optional) Set to `false` to return a SQL NULL value as the string "null", rather than as the value `null`. |
| `statement` | body | `string` | no | SQL statement to execute. See [Limitations of the SQL API](https://docs.snowflake.com/en/developer-guide/sql-api/intro.html#label-sql-api-limitations) for the lists of statements that are supported and not supported. |
| `database` | body | `string` | no | (Optional) Database in which the statement should be executed. The value in this field is case-sensitive. If you omit this field, the SQL API uses the database from the value of the `DEFAULT_NAMESPACE` property of the user. |
| `warehouse` | body | `string` | no | (Optional) Warehouse to use when executing the statement. The value in this field is case-sensitive. If you omit this field, the SQL API uses the value of the `DEFAULT_WAREHOUSE` property of the user. |
| `bindings` | body | `object` | no | (Optional) Values of [bind variables](https://docs.snowflake.com/en/developer-guide/sql-api/submitting-requests.html#label-sql-api-bind-variables) in the SQL statement. When executing the statement, Snowflake replaces placeholders (`?` and `:name`) in the statement with the provided values.  Example: `{"1":{"type":"FIXED","value":"123"},"2":{"type":"TEXT","value":"teststring"}}` |
| `parameters` | body | `object` | no | (Optional) Session [parameters](https://docs.snowflake.com/en/sql-reference/parameters) that you want to set for this request. |
| `timeout` | body | `number` | no | (Optional) Timeout in seconds for statement execution. To set the timeout to the maximum value (604800 seconds), set timeout to `0`. |
| `schema` | body | `string` | no | (Optional) Schema in which the statement should be executed. The value in this field is case-sensitive. If you omit this field, the SQL API uses the schema from the value of the `DEFAULT_NAMESPACE` property of the user. |
| `role` | body | `string` | no | (Optional) Role to use when executing the statement. The value in this field is case-sensitive. If you omit this field, the SQL API uses the value of the `DEFAULT_ROLE` property of the user. |
