A Resource Model is a description of a resource in your web application.

- [What are Resource Models used for?](#what-are-resource-models-used-for)
- [Where do I create and store Resource Models?](#where-do-i-create-and-store-resource-models)
- [Is there a JSON Schema for Resource Models?](#is-there-a-json-schema-for-resource-models)
- [Definition](#definition)

### What are Resource Models used for?

api-pls works by reading Resource Models. It uses them to do two things:

1. Create and modify tables in your database
2. Configure endpoints for you to use to interact with the data in your database

### Where do I create and store Resource Models?

Resource Models are generally stored as files in your project's repository. As you change your Resource Model definition, api-pls can run migrations to keep your database up to date. api-pls supports the following formats for your Resource Models:

- JavaScript files (exporting a POJO from a CommonJS module)
- JSON
- YAML

Note that only a subset of the Resource Model API is supported by the JSON and YAML files.

### Is there a JSON Schema for Resource Models?

Yes. You can download it here: [Resource Model JSON Schema](https://github.com/jmeas/api-pls/blob/master/lib/resource-model/resource-model-schema.json)

Note that given the nature of JSON Schema, it can only validate the serializable part of the Resource Model.

### Definition

This page documents all of the valid properties of a Resource Model, with examples. Although these examples use YAML, you may also use JSON, or JS, in your project if you prefer.

#### `name`

This is the name of the resource. It is also used as the name of the database table. Names must be unique
across your entire application. This is the only required property.

```yaml
name: 'book'
```

#### `plural_form`

The plural form of the resource name. If omitted, then it is computed by appending an "s" to the provided `name`. The plural form is the name that consumers of the API will use most often: it is used as the name of the URL and in the data transferred via HTTP.

```yaml
name: 'person'
plural_form: 'people'
```

#### `actions`

An object that determines which actions are allowed against this resource. For instance, if you're making a read-only resource, then you could disable the other CRUD operations.

```yaml
actions:
  read_one: true
  read_many: true
  create: false
  update: false
  delete: false
```

#### `pagination`

By default, all resources will be paginated from the API. You can use this option to configure the pagination strategy, or disable it entirely.

```yaml
# disable pagination
pagination: false
```

```yaml
# configure pagination
pagination:
  # the size of each page when the request does not specify a size
  default_page_size: 5
  # the page to return when the request does not specify a page
  default_page_number: 0
```

#### `attributes`

Attributes can be loosely thought of as the "data" associated with a resource. A person might have `first_name` and `last_name` attributes, for instance.

```yaml
attributes:
  # Short hand definition. This field is nullable.
  first_name: 'VARCHAR(30)'

  # Long hand definition. This can be used to set a field as non-nullable
  last_name:
    type: 'VARCHAR(30)'
    nullable: false
```

#### `relationships`

Resources are often related. For instance, a `cat` resource might have an owner, which is a `person` resource. Use this property of a Resource Model to describe those relationships. For more details on defining relationships, refer to [this page](https://github.com/jmeas/api-pls/wiki/Relationships).

```yaml
relationships:
  # This is the name of the field. The database column will store the foreign key as "owner_id"
  owner:
    # This must be a resource that also has its own Resource Model
    resource: 'person'
    # What kind of relationship they have. One of: "many-to-one", "one-to-many", "many-to-many", "one-to-one"
    cardinality: 'many-to-one'
    # Require that there is always an owner
    nullable: false
    # Whether or not this resource is the host or guest for this relationship. 
    # For more on hosted and guests relationships, see:
    # https://github.com/jmeas/api-pls/wiki/Relationships
    host: true

  # This short hand can be used when the relation name is the same as the
  # related resource, and this Resource Model is for the relationship host.
  nickname: "many-to-many"
```

#### `meta`

Meta is appropriate for any information that does not make sense as an `attribute` or a `relationship`. You 
may put anything that you want in `meta`. The structure a `meta` attribute is identical to the `attribute`, defined above.

```yaml
meta:
  # Short hand definition. This field is nullable.
  copyright: 'VARCHAR(30)'

  # Long hand definition. This can be used to set a field as non-nullable
  value:
    type: 'NUMERIC(9, 2)'
    nullable: false
```

#### `built_in_meta`

Resource Models come with two meta attributes out of the box: `created_at` and `updated_at`. They are date times
that reflect, well, when the model was created and updated. You can use this property of a Resource Model to
disable built in meta.

To learn more about how `updated_at` works, refer to [this page](https://github.com/jmeas/api-pls/wiki/updated_at-Details).

```yaml
built_in_meta:
  # Disable created_at
  created_at: false
  # Disable updated_at
  updated_at: false
```

#### `is_authorized({ resourceDefinition, req, crudAction })`

This is called for every request to CRUD a resource. Return `false` to cause the request to return a 401 Unauthorized response. This is only available when using a JavaScript file for your Model.

- `resourceDefinition`: a [Resource Definition](https://github.com/jmeas/api-pls/wiki/Resource-Definition) for the resource being targeted
- `req`: The Express request object
- `crudAction`: A string representing the crud action. One of `readOne`, `readMany`, `update`, `delete`, or `create`.