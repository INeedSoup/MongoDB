# MongoDB Notes

An Obsidian vault containing beginner-friendly MongoDB notes, examples, and quick references. The notes cover MongoDB basics, CRUD operations, query and update operators, aggregation pipelines, indexing, schema validation, Atlas, and related tools.

## Contents

1. [Introduction](1.%20Introduction.md)
2. [MongoDB Query API](2.%20MongoDB%20Query%20API.md)
3. [MongoDB Data Types](3.%20MongoDB%20Data%20Types.md)
4. [MongoDB Query Operators](4.%20MongoDB%20Query%20Operators.md)
5. [MongoDB Update Operators](5.%20MongoDB%20Update%20Operators.md)
6. [MongoDB Aggregation Pipelines](6.%20MongoDB%20Aggregation%20Pipelines.md)
7. [MongoDB Indexing & Search](7.%20MongoDB%20Indexing%20%26%20Search.md)
8. [Extra Topics](8.%20Extra.md)
9. [Learning Roadmap](Learning%20Roadmap.md)

## How to Use This Vault

- Open the folder in Obsidian for the best note-taking experience.
- Read the numbered notes in order if you are new to MongoDB.
- Use the query, update, aggregation, and indexing notes as quick references while practicing in `mongosh`.

## Suggested Practice Setup

Install or open one of the following:

- MongoDB Atlas free cluster
- Local MongoDB Community Server
- MongoDB Shell (`mongosh`)
- MongoDB Compass

Then create a practice database:

```javascript
use blog
db.posts.insertOne({
  title: "First post",
  category: "Learning",
  likes: 1,
  tags: ["mongodb", "notes"],
  createdAt: new Date()
})
```

## Repository Notes

This repository tracks the learning notes and stable Obsidian configuration. Local workspace state, plugin folders, temporary files, and operating system metadata are ignored.
