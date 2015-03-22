LiteDB implements ACID transactions across multiple documents like a RDBMS database.

```C#
using(var db = new LiteDatabase("mydata.db"))
{
    var col = db.GetCollection<Customer>("customer");

    db.BeginTrans();

    col.Insert(new Customer { Name = "John Doe" });
    col.Insert(new Customer { Name = "Joanna Doe" });
    col.Insert(new Customer { Name = "Foo Bar" });

    db.Commit();
}
```

### How transactions works

- LiteDB use `CacheService` to read and track all used pages. When a page change, LiteDB keeps in memory this changes until an `Commit()` is called. 
- If a `Rollback()` are called, `CacheService` clear all dirty pages and disk has no changes
- LiteDB is not a **Thread Safe**. To do concurrency, you must open many instances of `LiteDatabase`
- Transaction are allowed only one process at time. If one process call `BeginTrans()` no other process can begin another transaction. If other processes call `BeginTrans()` they must wait until first process finish transaction (with `Commit()` or `Rollback()`). This waiting has an 1 minute timeout (can be changed in connection string)
- During a transaction all others process can read data from disk. But, when first process start writing in disk  - on `Commit()` - all other process can't read new data on disk. Data disk, in this moment, can be inconsistent. Processes must be wait.
- Transaction are required to LiteDB works. If omitted, write operations (`Insert()`, `Update()`, `Delete()`, ...)  will be create an auto transaction for each operation. This is very slow if you compare to use `BeginTrans()` at start and `Commit()` on end.

### Thead Safe

### Nested transactions

LiteDB supports nested transactions. You can have many `BeginTrans()` and `Commit()` inside a transaction. All nested transaction just are treated like a simple stack. Only main `Commit()` will write all data in disk.

But, if a `Rollback()` occurs during any transaction (main or nested) rollback command wil be executed and transaction stack are cleared.

Exception inside write operation causes rollback.

```C#
using(var db = new LiteDatabase("mydata.db"))
{
    var col = db.GetCollection("customer");

    db.BeginTrans();
    col.Insert(new Customer { Id = 1, Name = "John" });

    db.BeginTrans();
    col.Insert(new Customer { Id = 2, Name = "Joana" });
    db.Commit(); // Only remove last transaction of the stack 

    col.Insert(new Customer { Id = 1, Name = "Foo Bar" }); // Causes index duplicate key

    // An exception will be throw and a rollback will revert all data
    // no data will be saved! 

    db.Commit();
}
```

- If a rollback are called during an inner transaction, outer transaction are rollback.
- Any internal write operation error call `Rollback()`

- LiteDB uses .NET `FileStream.Lock()` to manage data between processes.

```C#

```



- transaction
- concurrency
- file lock
- thread safe
- dispose