LiteDB implements ACID transactions across multiple documents like a RDBMS database.

```C#
using(var db = new LiteDatabase("mydata.db"))
{
    var col = db.GetCollection<Customer>("customer");

    using(var trans = db.BeginTrans())
    {
        col.Insert(new Customer { Name = "John Doe" });
        col.Insert(new Customer { Name = "Joanna Doe" });
        col.Insert(new Customer { Name = "Foo Bar" });

        trans.Commit();
    } // all or none!
}
```

### How transactions works

LiteDB use `CacheService` to track pages that are read from disk. When a page change, cache keeps in memory this changes until an `Commit()` is called. Until commit, no change occurs on data file, just on memory. If a `Rollback()` are called, cache service discard all changed pages.

Transaction are required to LiteDB works. If omitted in write operations, like `Insert()`, `Update()` and `Delete()`, LiteDB will create an auto transaction for each operation. This is a slow solution if you compare to use `BeginTrans()` at start and `Commit()` on end, because auto transaction writes on disk after each document change.

### Concurrency

LiteDB v3 supports thread-safe, so you can share you database instance object with all threads are you using. It's best usage of LiteDB because all cached pages are maintained by this single instance. When you call `Dispose`, datafile is closed and all memory cache are clear. LiteDB v3 support only a single file connection - no more file concurrency.

### Nested transactions

LiteDB supports nested transactions. You can have nested `BeginTrans()` and `Commit()` inside a main transaction. All nested transaction just are treated like a simple stack counter. Only main transaction `Commit()` will write all changes in disk.

But, if a `Rollback()` occurs during any transaction (main or nested) rollback command will be executed and transaction stack are cleared.

LiteDB throws exceptions and rollback transaction when has any error occurs during an write operation, like insert duplicate key.

```C#
using(var db = new LiteDatabase("mydata.db"))
{
    var col = db.GetCollection("customer");

    using(var trans1 = db.BeginTrans())
    {
        col.Insert(new Customer { Id = 1, Name = "John" });

        using(var trans2 = db.BeginTrans()) // Stack +1
        {
            col.Insert(new Customer { Id = 2, Name = "Joana" });

            trans2.Commit(); // Stack -1
        }

        col.Insert(new Customer { Id = 1, Name = "Foo Bar" }); // Causes index duplicate key

        // An exception will be throw and a rollback will revert all data
        // no data will be saved! 
        trans1.Commit();
    }
}
```