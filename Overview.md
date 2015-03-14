# Data Modeling

LiteDB is a document database store. Documents are schemaless data strucutre stored in BSON data format (BSON are Binary JSON).

Each document are in one collections. Each collection can handle any document structure. However, it's a good pratice that all documents in same collection has a similar data structure.

See below a simple comparation sheet between document database store and SQL database.

|LiteDB Document Store |SQL Database|
|----------------------|------------|
|Database              |Database    |
|Collection            |Table       |
|Document              |Row         |
|Document field        |Table Field |
|`_id` field           |Primary Key |
|Index                 |Table Index |

## Document Structure

Documents in LiteDB are multiples key-value pairs. See below a JSON document

```JS
{
    _id: 1,
    name: { first: "John", last: "Doe" },
    age: 37,
    salary: 3000.0,
    createdDate: { $date: "2014-10-30T00:00:00.00Z" },
    phones: ["8000-0000", "9000-0000"]
}
```

The above fields have the following data types:

- `_id` contains document primary key - an unique value in collection
- `name` containts an embedded document with `first` and `last` fields
- `age` contains a `Int32` value
- `salary` contains a `Double` value
- `createDate` contains a `DateTime` value
- `phones` contains an array of `String`

Document key string must be:

- Starts with a letter, a number or `_`
- Contains only letters, numbers, `_` and `-`
- Keys are case-sensitive
- Duplicate keys are not allowed

Document limits:

- Documents are limited in 1Mb size after BSON serialization. This size includes all extra bytes that are used on BSON
- When a field will be indexed, the value must be less then 512 bytes after BSON serialize.

Document fields:

- LiteDB keeps original field order, including POCO classes. The only exception is for `_id` field that will be always first field. If `_id` field are not in first order, LiteDB will force to first place. 
- `_id` field can be any BSON data type, except: `Null`, `MinValue` or `MaxValue`
- `_id` is unique indexed field, so value must be less then 512 bytes
