By default, all resources you create will be paginated. You can configure this in [the Resource Model](https://github.com/jmeas/api-pls/wiki/Resource-Model#pagination).

Any data that is paginated will have a top-level `links` property that has the following pagination-related links:

- `first`: the first page that has data
- `last`: the last page that has data
- `prev`: the first page that has data
- `next`: the first page that has data

### `null` Links

In certain situations, one or more of these links can be `null`, rather than being a URL. The following sections describes when each of the above links will be `null`:

#### `first` / `last`

These two links are only `null` when there are no resources of this type at all in the database. For instance, if you create a brand new resource, and query it before creating any of that resource, then you will get `null` for these links.

If there is at least one of these resources, then both of these will be URLs.

#### `next`

This will be `null` anytime you are at a page equal to or greater than the `last` page. It is also `null` where there are no resources of this type in the database. 

#### `prev`

This is `null` when you are at the first page. It is also `null` where there are no resources of this type in the database. 