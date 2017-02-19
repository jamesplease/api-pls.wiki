api-pls supports the following relationships between resources:

- one-to-one
- many-to-one
- one-to-many
- many-to-many

Self-referential relationships are also supported (for instance, a "person" who has friends, which are also "person" resources).

### Defining Relationships

Like most things that are resource-related, relationships are defined in your Resource Models. You can view the documentation around the `relationships` property of Resource Models [here](https://github.com/jmeas/api-pls/wiki/Resource-Model#relationships).

Although relationships often involve two different resources, you only need to define the relationship on one of the two models. This is because every relationship has a "host," and a "guest." Although every relationship has a host and a guest, you only need to define the host relationship. The distinction between hosts and guests is discussed later in this article.

### Tips for Defining Relationships

One tip for defining your relationships is to define it on whichever resource seems to make the most sense. For instance, if you have a one-to-one relationship between a "person" resource and a "ring" resource, you might decide to define the relationship on the "person" Resource Model. This is because it seems more natural to say that each person has one ring, rather than saying that each ring has one person (although technically they are equivalent statements).

Note that api-pls doesn't actually care which one you define it on, so you may choose to ignore that bit of advice if you desire.

### The "Host" Resource

Relationships necessarily involve two resources. One of these resources is the host, and the other is the guest. This distinction is important from a technical standpoint.

There are two reasons why host and guest relationships exist.

The first reason is that although a relationship involves two resources, this idea of a "host" and a "guest" enables you to only need to specify the relationship in one Resource Model. The guest can be configured automatically from a host definition.

The second reason is related to how relationships are stored in the database. In api-pls, each Resource Model that you define is given its own table in the database. All relationships (aside from "many-to-many") are stored in the database with a foreign key in one of the resource's table. The table that has the foreign key is the host resource.

This fact has several ramifications for configuring your relationships:

- Any relationship with a many-to-one cardinality **must** be the host, due to the way that foreign keys are stored for many-to-one cardinalities.
- Conversely, all one-to-many relationships **must** be the guest, for the same reason.
- One-to-one and many-to-many relationships have no restrictions on which is the guest and which is the host

### Many-to-many relationships

Many-to-many relationships are stored in an associative table (also sometimes referred to as a join table). 