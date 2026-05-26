# MongoDB Learning Roadmap

Use this roadmap as a checklist while moving through the vault.

## 1. Core Concepts

- Understand databases, collections, and documents.
- Learn how BSON differs from plain JSON.
- Compare document modeling with relational tables.

## 2. Basic Shell Workflow

- Connect with `mongosh`.
- Use `show dbs`, `use <database>`, and `show collections`.
- Create documents with `insertOne()` and `insertMany()`.
- Read documents with `find()` and `findOne()`.

## 3. CRUD Practice

- Filter documents with query objects.
- Use projections to include or exclude fields.
- Update documents with `$set`, `$inc`, `$unset`, and `upsert`.
- Delete documents with `deleteOne()` and `deleteMany()`.

## 4. Query Operators

- Practice comparison operators such as `$eq`, `$gt`, `$gte`, `$lt`, `$lte`, and `$in`.
- Combine filters with `$and`, `$or`, `$nor`, and `$not`.
- Try evaluation operators such as `$regex` and `$text`.

## 5. Aggregation

- Start with `$match`, `$project`, `$sort`, and `$limit`.
- Group data with `$group`.
- Add calculated fields with `$addFields`.
- Count results with `$count`.
- Join collections with `$lookup`.

## 6. Performance and Modeling

- Create indexes for common query patterns.
- Use `explain()` to inspect query plans.
- Avoid adding indexes that are not used by real queries.
- Model documents around application access patterns.

## 7. Next Topics to Add

- Relationships: embedded documents vs references.
- Transactions and sessions.
- Schema design patterns.
- Atlas Search basics.
- Backups, exports, and imports.
- Driver examples in JavaScript or Python.
