---
title: MongoDB for SQL Server Developers
tags: [mongodb, nosql, database, gap, interview]
aliases: [MongoDB intro, MongoDB basics, document database, mongosh]
---
# MongoDB for SQL Server Developers

> [!abstract] Definition (brief)
> **MongoDB** is a **document database**. It stores records as JSON-like documents (BSON) grouped in collections, with no fixed schema enforced by default. You model data around how the application reads it, often embedding related data in one document where SQL would join several tables.

> [!warning] This is a gap, not a skill
> MongoDB is not in your CV or [[My Stories]]. This note is for learning it. Say "I haven't used it in production" and give the honest bridge: you have worked with SQL Server and with Cosmos DB, which is also a document database ([[Database Scaling]]).

## Vocabulary map

| SQL Server | MongoDB | Note |
|---|---|---|
| Database | Database | Same idea |
| Table | Collection | Documents in one collection need not share fields |
| Row | Document | JSON-like, can nest objects and arrays |
| Column | Field | Types are per value |
| Primary key | `_id` | Added automatically as an `ObjectId` if you do not give one; always unique and indexed |
| Index | Index | B-tree style; create them for your filters and sorts |
| JOIN | Embedding, or `$lookup` | Prefer embedding data read together; `$lookup` exists but is not the main tool |
| `GROUP BY` | Aggregation pipeline (`$group`) | A series of stages |
| Transaction | Multi-document transaction | Supported on replica sets; most designs aim to need a single-document write |

## Queries side by side

Collection `orders`, documents like `{ customerId: 7, status: "paid", total: 1200, items: [ { sku: "A1", qty: 2 } ] }`.

| Task | SQL | `mongosh` |
|---|---|---|
| Insert | `INSERT INTO Orders ...` | `db.orders.insertOne({ customerId: 7, status: "paid", total: 1200 })` |
| Filter | `SELECT * FROM Orders WHERE Status = 'paid' AND Total > 1000` | `db.orders.find({ status: "paid", total: { $gt: 1000 } })` |
| Columns and order | `SELECT CustomerId, Total ... ORDER BY Total DESC` | `db.orders.find({}, { customerId: 1, total: 1, _id: 0 }).sort({ total: -1 })` |
| Update | `UPDATE Orders SET Status='shipped' WHERE Id=...` | `db.orders.updateOne({ _id: id }, { $set: { status: "shipped" } })` |
| Delete | `DELETE FROM Orders WHERE ...` | `db.orders.deleteOne({ _id: id })` |
| Count | `SELECT COUNT(*)` | `db.orders.countDocuments({ status: "paid" })` |
| Group | `SELECT CustomerId, SUM(Total) ... GROUP BY CustomerId` | `db.orders.aggregate([ { $match: { status: "paid" } }, { $group: { _id: "$customerId", total: { $sum: "$total" } } }, { $sort: { total: -1 } } ])` |
| Index | `CREATE INDEX ... ON Orders(CustomerId, Status)` | `db.orders.createIndex({ customerId: 1, status: 1 })` |

## From C#

Official package: `MongoDB.Driver`. All the calls have async versions.

```csharp
using MongoDB.Bson;
using MongoDB.Bson.Serialization.Attributes;
using MongoDB.Driver;

public class Order
{
    [BsonId] [BsonRepresentation(BsonType.ObjectId)]
    public string? Id { get; set; }
    public int CustomerId { get; set; }
    public string Status { get; set; } = "new";
    public decimal Total { get; set; }
}

// Register one MongoClient for the whole app (it is thread-safe and pools connections).
var client = new MongoClient(Environment.GetEnvironmentVariable("MONGO_URL")); // never hard-code the connection string
var orders = client.GetDatabase("shop").GetCollection<Order>("orders");

await orders.InsertOneAsync(new Order { CustomerId = 7, Status = "paid", Total = 1200m });

var big = await orders.Find(o => o.Status == "paid" && o.Total > 1000m)
                      .SortByDescending(o => o.Total)
                      .ToListAsync();

await orders.UpdateOneAsync(o => o.Id == id, Builders<Order>.Update.Set(o => o.Status, "shipped"));
```

In ASP.NET Core you register `IMongoClient` as a **singleton** in DI ([[Dependency Injection]]) and inject it where needed.

## Modelling: embed or reference

| Embed when | Reference when |
|---|---|
| The child is read with the parent every time (order and its line items) | The child is shared or large (customer used by many orders) |
| The child list is bounded and small | The child list grows without limit |
| You want a single atomic write | You need to query the child on its own, often |

A document has a size limit (16 MB), so an unbounded embedded array is a design mistake.

## Indexes and performance

- Without an index, a query scans the whole collection. Add an index for fields you filter and sort on; put equality fields first, then sort, then range (the same instinct as a composite index in SQL Server).
- `db.orders.find({...}).explain("executionStats")` is the equivalent of an execution plan: look for an index scan rather than a collection scan.
- Each extra index slows writes and uses memory.

## When to choose it, and when not

- Good fit: data that varies in shape, documents read as a whole, fast iteration on the schema, large volumes of event or catalog-style data.
- Poor fit: heavy multi-table reporting, many-to-many data with strict integrity, or work built on multi-row transactions. SQL Server is the better tool there.
- You do not have to pick one: many systems keep money-style, relational data in SQL and put flexible data in a document store.

## Interview Q&A

> [!question]- You have used SQL Server and Cosmos DB. How would you pick MongoDB over SQL?
> I would ask how the data is read. If an object is read and written as one unit and its shape varies, a document store removes joins and schema migrations. If I need strict relations, constraints and reporting across entities, I stay with SQL. For a wallet or ledger I would keep SQL.

> [!question]- What is the `_id` field?
> The primary key of a document. Unique within the collection and indexed automatically. If you do not supply one, the driver generates an `ObjectId`.

> [!question]- How do you speed up a slow MongoDB query?
> Check `explain` for a collection scan, add an index matching the filter and sort, return only needed fields with a projection, and look at whether the document shape forces extra reads.

> [!tip] Your experience
> None of this is MongoDB experience. What is real: query optimization on SQL Server and Cosmos DB at TNW and NAF. Use it as the bridge, then say what you have started learning.

Related: [[Genspark Gap-Closing Plan]] · [[ORM and EF Core]] · [[Database Scaling]] · [[Genspark JD Analysis]]
