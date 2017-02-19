The ["updated_at" meta value](https://github.com/jmeas/api-pls/wiki/Resource-Model#built_in_meta) that comes built in to resources can be relied on to provide you with the date time of when the resource was last updated.

Most of the time, it should behave exactly as you'd expect: when you update the resource, then the `updated_at` value will change to reflect the time that the update occurred.

However, due to the way relationships are stored in the underlying Postgres database, `updated_at` will behave differently for the different relationship types. If you intend to rely on `updated_at` for resources with relationships, then understanding how changes to those relationships affect `updated_at` could be useful to you.

#### one-to-one

Any update to the relationship will change the `updated_at` of both resources involved.

#### many-to-one

Updates to the relationship only affect the "one" in the relationship, and not the many. For instance, if a person has many cats, and one of those cats is later removed, only that cat will have its `updated_at` changed. The person's `updated_at` will remain unchanged.

#### many-to-many

Any change to this type of relationship will not change the `updated_at` of either resource involved.

---

For more information on relationships, how they're stored in the database, and how this may affect you, please refer to the [[Relationships|relationships]] page.
