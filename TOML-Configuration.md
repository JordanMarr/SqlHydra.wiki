
| Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Required | Description |
| -------- | ----- | ------- |
| [general]  | Required | This section contains general settings. |
| connection | Required | The database connection string |
| output | Required | A path to the generated .fs output file (relative paths are valid) |
| namespace | Required | The namespace of the generated .fs output file |
| cli_mutable | Required | If this argument exists, a `[<CLIMutable>]` attribute will be added to each record. |
| [readers]  | Optional | This optional section contains settings that apply to the data readers feature. |
| reader_type | Required | Generates data readers for each table. You can optionally override the default ADO.NET IDataReader type. Ex: "System.Data.SqlClient.SqlDataReader"
| [filters]  | Optional | This optional section applies schema/table filters using globbing patterns supported by [Glob](https://github.com/kthompson/glob/). |
| include | Required | A globbing pattern that specifies schemas/tables to include as: "{schema}/{table}"
| exclude | Required | A globbing pattern that specifies schemas/tables to exclude as: "{schema}/{table}"
