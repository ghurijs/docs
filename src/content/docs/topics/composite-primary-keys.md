---
title: Composite primary keys
description: Models whose primary key is made of several fields (CompositePrimaryKey), how to query and migrate them, and what does not support them yet.
---

A model can use a primary key made of several fields with `CompositePrimaryKey`, as in Django 5.2+.
The table gets a `PRIMARY KEY (a, b)` constraint, on D1, SQLite and PostgreSQL alike, and no `id`
column.

```ts title="orders/models.ts"
import { CASCADE, CompositePrimaryKey, ForeignKey, IntegerField, Model } from '@ghuri/orm'

export class OrderLineItem extends Model({
  pk: new CompositePrimaryKey('productId', 'orderId'),
  product: new ForeignKey(() => Product, { onDelete: CASCADE }),
  order: new ForeignKey(() => Order, { onDelete: CASCADE }),
  quantity: new IntegerField(),
}) {}
```

The field must be named `pk`. Its arguments are the member fields, by name (`'product'`) or by
attname (`'productId'`). Members are ordinary concrete fields: they can't be `null: true`, can't be
an `AutoField` and must belong to the model itself. A `CompositePrimaryKey` has no column, default
or `dbColumn`, and is not editable. `ghuri check` reports members that break these rules
(`models.E042`).

## The `pk` value

`instance.pk` is an array with one value per member, in key order. Assign an array (or pass `pk` to
the constructor or `create()`) to set every member:

```ts
const item = await OrderLineItem.objects.create({ product, order, quantity: 2 })
item.pk                      // [3, 'A755H'] — the productId and orderId
item.pk = [4, 'B142C']       // sets productId and orderId
new OrderLineItem({ pk: [4, 'B142C'], quantity: 1 })
```

`OrderLineItem._meta.pk` is the `CompositePrimaryKey` field, `_meta.pkFields` the member fields and
`_meta.isCompositePk` is `true`. The members keep `primaryKey: false`, as in Django.

## Queries

Filter on `pk` with an array, or with a list of arrays for `pk__in`:

```ts
await OrderLineItem.objects.get({ pk: [3, 'A755H'] })
await OrderLineItem.objects.filter({ pk__in: [[3, 'A755H'], [4, 'B142C']] })
await OrderLineItem.objects.filter({ pk__in: OrderLineItem.objects.filter({ quantity__gte: 2 }) })
await OrderLineItem.objects.filter({ pk__gt: [3, 'A755H'] })   // tuple comparison
```

The `pk` lookups are `exact`, `in`, `gt`, `gte`, `lt`, `lte` and `isnull`. A value that isn't an
array of the right length throws a `TypeError` (`'exact' lookup of 'pk' must have 2 elements`).
On SQLite and D1, a long `pk__in` list is sent as one JSON parameter, so it fits D1's limit on
bound parameters.

`orderBy('pk')` orders by each member. `values('pk')` and `valuesList('pk', { flat: true })` return
the arrays. `save()`, `delete()`, `refreshFromDb()`, `update()`, `bulkCreate()`, `bulkUpdate()` and
the deletion collector match rows on every member column.

Aggregates follow Django: `Count('pk')` counts rows. Other aggregates of a composite key, and
`Count('pk', { distinct: true })`, throw a `TypeError`
(`Max expression does not support composite primary keys.`).

`inBulk()` can't key its `Map` by an array, so it throws on a composite key: use
`filter({ pk__in: [...] })`.

## Migrations

`makemigrations` writes the key into `CreateModel`:

```ts
ops.CreateModel({
  name: 'OrderLineItem',
  fields: {
    pk: { type: 'CompositePrimaryKey', fieldNames: ['productId', 'orderId'] },
    product: { type: 'ForeignKey', to: 'orders.Product', onDelete: 'CASCADE', dbIndex: true },
    // …
  },
}),
```

Other fields can be added, altered and removed as usual (SQLite table rebuilds keep the key), and
renaming a member updates the key. As in Django, **you can't migrate a table to or from a composite
primary key, or add or remove members**: `makemigrations` and the schema editor stop with an error.
Create a new model, copy the rows over in a data migration (`ops.RunCode`), then delete the old
model.

## Relations and the rest of Ghuri

A model with a composite primary key can have foreign keys to other models, and those models get
reverse managers to it (`product.orderLineItemSet`). Prefetching and `selectRelated()` work.

What doesn't work yet:

- **Relations to a composite-key model.** A `ForeignKey`, `OneToOneField` or `ManyToManyField`
  pointing at such a model is a system check error (`fields.E347`), and using it throws. A foreign
  key with `toField` naming a unique, non-key field works. Django's `ForeignObject`
  (`from_fields` / `to_fields`) has no Ghuri equivalent yet.
- **Admin.** `site.register()` throws `ImproperlyConfigured`, as in Django.
- **REST framework.** `ModelSerializer` leaves `pk` out of `'__all__'` (the member fields are
  serialized as usual); list `'pk'` explicitly for a read-only array. Viewsets and hyperlinked
  serializers that look objects up by `pk` throw `ImproperlyConfigured`: set `lookupField` to a
  unique field.
- **GraphQL.** A `ModelType` exposes the members, and `pk: [ID!]!` only when `fields` lists it.
  A relay `Node` type needs a single-value ID: it throws `GraphQLConfigurationError` unless the
  type defines `resolveId()` and `getNode()`. Mutations that update or delete by `pk` need
  `Meta.lookupField`.
- **Agents.** `ModelTools` supports `list` and `create` only; `retrieve`, `update` and `delete`
  look objects up by `pk` and throw `ImproperlyConfigured`.
- **Fixtures.** `dumpdata` writes `"pk": [3, "A755H"]`; `loaddata` accepts that list or Django's
  JSON string form (`"[3, \"A755H\"]"`).
