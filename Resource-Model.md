Resource Models can be JSON or YAML files. Resource Models are used to configure tables in your database. They are also used to set up the API interface for interacting with that resource.

This file documents all of the valid properties of a Resource Model, with examples.

### `name`

This is the name of the resource. It is also used as the name of the database table. Names must be unique
across your entire application. This is the only required property.

```yaml
name: 'book'
```

### `plural_form`

The plural form of the resource name. If omitted, then it is computed by appending an "s" to the provided `name`.

```yaml
name: 'person'
plural_form: 'people'
```

### `actions`

An object that determines which actions are allowed against this resource. For instance, if you're making a read-only resource, then you could disable the other CRUD operations.

```
actions:
  readOne: true
  readMany: true
  create: false
  update: false
  delete: false
```

