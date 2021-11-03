
| Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Required | Description |
| -------- | ----- | ------- |
| [general]  | Required | This section contains general settings. |
| connection | Required | The database connection string |
| output | Required | A path to the generated .fs output file (relative paths are valid) |
| namespace | Required | The namespace of the generated .fs output file |
| cli_mutable | Required | If this argument exists, a `[<CLIMutable>]` attribute will be added to each record. |
| [readers]  | Optional | This optional section contains settings that apply to generating a `HydraReader` for your database. (This option should be enabled if you are using the SqlHydra.Query library.) |
| reader_type | Required | Generates data readers for each table. You can optionally override the default ADO.NET IDataReader type. Ex: "System.Data.SqlClient.SqlDataReader"
| [filters]  | Optional | This optional section applies schema/table filters using globbing patterns. |
| include | Required | One or more globbing patterns that specify schemas/tables to include as: "{schema}/{table}"
| exclude | Required | One or more globbing patterns that specify schemas/tables to exclude as: "{schema}/{table}"


## Filtering
Generated tables can be filtered by applying globbing patterns supported by [Glob](https://github.com/kthompson/glob/).

_All filters are case-sensitive!_

### Table Filters

#### Include all tables from the `dbo` schema:
```
[filters]
include = [ "dbo/*" ]
exclude = [ ]
```

#### Exclude all tables from the `prod` schema:
_Note that at least one include is required (includes are applied first, and then excludes are subtracted)._
```
[filters]
include = [ "*" ]
exclude = [ "prod/*" ]
```

#### Include all tables that start with "dev" or "test", and exclude tables that contain "123":
```
[filters]
include = [ "*/dev*", "*/test*" ]
exclude = [ "*/*123*" ]
```

### Column Filters
All column filter patterns must contain a `.` to separate the table from the column. 


#### Exclude dbo.Person.FName and dbo.Person.LName columns:
```
[filters]
include = [ "*.*" ]
exclude = [ "dbo/Person.FName", "dbo/Person.LName" ]
```

#### Exclude any column in any schema/table that starts with an `_`.
```
[filters]
include = [ "*.*" ]
exclude = [ "*._*" ]
```