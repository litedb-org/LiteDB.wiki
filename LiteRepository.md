`LiteRepository` is a new class to access your database. LiteRepository is implemented over `LiteDatabase` and is just a layer to quick access your data without `LiteCollection` class and fluent query

```C#
using(var db = new LiteRepository(connectionstring))
{
    // simple access insert/update/upsert/delete
    db.Insert<Product>(new RProduct { ProductName = "Table", Price = 100 });

    db.Delete<Product>(x => x.Price == 100);

    // query using fluent query
    var result = db.Query<Order>()
        .Include(x => x.Products)
        .Where(x => x.Date == DateTime.Today)
        .Where(x => x.Active)
        .Skip(10)
        .Limit(20)
        .ToList();

}
```

Collection names could be omited and will be resolved by new `BsonMapper.ResolveCollectionName` function (default: `typeof(T).Name`)