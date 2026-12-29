# Generic Entity Library

A TypeScript library for managing entities through repository interfaces, with
an in-memory implementation included.

## Features

- Generic `IEntity` model with a string `eid`
- Common CRUD operations through `IEntityRepository`
- SQL and NoSQL repository interfaces
- `MemoryRepository` for development and tests
- Optional sorting in `MemoryRepository.findAll`

PostgreSQL and MongoDB implementations are **not included**. The SQL and NoSQL
interfaces define contracts that database-specific adapters can implement.

## Installation

The package is published to the GitHub Packages npm registry as
`@kerrickchan/ientity`.

Authenticate npm to GitHub Packages first. You need a GitHub token with access
to read this package, then configure npm for your user or project:

```bash
npm config set @kerrickchan:registry https://npm.pkg.github.com
npm config set //npm.pkg.github.com/:_authToken YOUR_GITHUB_TOKEN
```

Avoid committing registry credentials to `.npmrc` or other project files. Use
your environment's npm authentication mechanism instead.

Install the package:

```bash
npm install @kerrickchan/ientity
```

## Usage

The package exports entity and repository types plus `MemoryRepository`.

### Define an entity

```ts
import { IEntity } from '@kerrickchan/ientity';

interface UserEntity extends IEntity {
  name: string;
  age: number;
}

const user: UserEntity = {
  eid: 'user-1',
  name: 'John',
  age: 30,
  createdAt: new Date(),
};
```

### Create a repository and save an entity

```ts
import { MemoryRepository } from '@kerrickchan/ientity';

const users = new MemoryRepository<UserEntity>();
const savedUser = await users.save(user);
```

`save` stores the entity in memory and returns a copy with a new `createdAt`
date. Data lasts only for the lifetime of that repository instance.

### Find entities

```ts
const allUsers = await users.findAll();
const byEid = await users.findByEid('user-1'); // UserEntity | null
```

`MemoryRepository` also provides `findBySqlId(id)` and `findByNoSqlid(_id)`.
These are convenience methods on the in-memory adapter, not database queries.

### Sort results

```ts
const usersByName = await users.findAll({ sort: { name: 'ASC' } });
const oldestFirst = await users.findAll({ sort: { age: 'DESC' } });
```

### Update an entity

```ts
const updatedUser = await users.update({
  eid: 'user-1',
  name: 'John Doe',
});
```

The entity must exist. `update` merges the supplied fields and sets `updatedAt`
to the current date. It throws `Error('Entity not found')` otherwise.

### Remove an entity

```ts
const removedUser = await users.remove('user-1');
```

`remove` deletes the entity and returns it. It throws
`Error('Entity not found')` if the `eid` does not exist.

## Development

Install dependencies and run the test suite:

```bash
npm install
npm test
```

## Repository API

- `save(entity)` — add an entity
- `findAll(options?)` — list entities, optionally sorted
- `findByEid(eid)` — find one entity or return `null`
- `update(entity)` — partially update an existing entity
- `remove(eid)` — remove and return an entity
