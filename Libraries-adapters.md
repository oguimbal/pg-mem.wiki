## 👉 pg-native

You can ask `pg-mem` to get you an object wich implements the same behaviour as [pg-native](https://github.com/brianc/node-pg-native).


```typescript
// instead of
import Client from 'pg-native';

// use:
import {newDb} from 'pg-mem';
const Client = newDb().adapters.createPgNative();
```


## 👉 node-postgres (pg)

You can use `pg-mem` to get a memory version of the [node-postgres (pg)](https://github.com/brianc/node-postgres) module.

```typescript
// instead of
import {Client} from 'pg';

// use:
import {newDb} from 'pg-mem';
const {Client} = newDb().adapters.createPg();
```


## 👉 pg-promise (pgp)

You can ask `pg-mem` to get you a [pg-promise](https://github.com/vitaly-t/pg-promise) instance bound to this db.

⚠ This requires `pg-promise@10.8.7` or newer.

```typescript
// instead of
import pgp from 'pg-promise';
const pg = pgp(opts)

// use:
import {newDb} from 'pg-mem';
const pg = await newDb().adapters.createPgPromise();

// then use it like you would with pg-promise
await pg.connect();
```

## 👉 slonik

You can use `pg-mem` to get a memory version of a [slonik](https://github.com/gajus/slonik) pool.

```typescript
// instead of
import {createPool} from 'slonik';
const pool = createPool(/* args */);

// use:
import {newDb} from 'pg-mem';
const pool = newDb().adapters.createSlonik();
```


## 👉 Typeorm

You can use `pg-mem` as a backend database for [Typeorm](https://github.com/typeorm/typeorm)
Usage:
```typescript
const db = newDb();
const connection = await db.adapters.createTypeormConnection({
    type: 'postgres',
    entities: [/* your entities here ! */]
})

// create schema
await connection.synchronize();

// => you now can use your typeorm connection !
```

See detailed examples [here](../blob/master/samples/typeorm/simple.ts) and [here](../blob/master/samples/typeorm/joins.ts).

See [restore points](../blob/master/readme.md#rollback-to-a-previous-state) to avoid running schema creation  (`.synchronize()`) on each test.

__NB: Restore points only work if the schema has not been changed after the restore point has been created__

note: You must install `typeorm` module first.



## 👉 Knex

You can use `pg-mem` as a backend database for [Knex](https://github.com/knex/knex)

Usage:
```typescript
const db = newDb();

// use this instead of require('knex')({ ... })
const knex = await db.adapters.createKnex() as import('knex');

// => use 'knex' as usual
knex.schema.createTable(...)
```

See detailed example [here](../blob/master/samples/knex/knex.ts)

See [restore points](../blob/master/readme.md#rollback-to-a-previous-state) to avoid running schema creation (your `.createTable()`s calls) on each test.

__NB: Restore points only work if the schema has not been changed after the restore point has been created__

note: You must install `knex` module first.




## 👉 Mikro-orm

You can use `pg-mem` as a backend database for [mikro-orm](https://github.com/mikro-orm/mikro-orm)

Usage:
```typescript
const db = newDb();
const orm: MikroORM = await db.adapters.createMikroOrm({
    entities: [/* your entities here ! */],
})

// create schema
await orm.getSchemaGenerator().synchronize();

// => you now can use mikro-orm as you are used to !
```

See detailed examples [here](../blob/master/samples/mikro-orm/mikro-orm.ts)

See [restore points](../blob/master/readme.md#rollback-to-a-previous-state) to avoid running schema creation  (`.synchronize()`) on each test.

__NB: Restore points only work if the schema has not been changed after the restore point has been created__

note: You must install `@mikro-orm/core` and `@mikro-orm/postgresql` modules first.

