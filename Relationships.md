api-pls supports the following relationships between resources:

- one-to-one
- many-to-one
- many-to-many

Self-referential relationships are also supported (for instance, a "person" who has friends, which are also "person" resources).

### Defining Relationships

Like most things that are resource-related, relationships are defined in your Resource Models. You can view the documentation around the `relationships` property of Resource Models [here](https://github.com/jmeas/api-pls/wiki/Resource-Model#relationships).

Although relationships often involve two different resources, you should only define the relationship on one of the two models. Should you define the relationship on both resources involved in the relationship, then api-pls will be unable to work with your Resource Models, and it will throw an error.

One tip for defining your relationships is to define it on whichever resource seems to make the most sense. For instance, if you have a one-to-one relationship between a "person" resource and a "ring" resource, you might decide to define the relationship on the "person" Resource Model. This is because it seems more natural to say that each person has one ring, rather than saying that each ring has one person (although they are technically equivalent statements).

Note that api-pls doesn't matter which you define it on, so you may choose to ignore that bit of advice if you desire. Just be sure to only define the relationship on only **one** of the resources.

### The "Host" Resource

As explained above, only one of the resources in a relationship will have the relationship described in its Resource Model. The resource that has the relationship in its Resource Model is called the Host resource.

Knowledge of Host Resources is useful to help with an understanding of the technical inner workings of api-pls, such as what's described in the rest of this article.

Keep in mind that knowledge of what Host Resources are for is not necessary to successfully build and deploy applications with api-pls.

### Relationships in the Database

This section will describe how api-pls represents your relationships in the database. It is coming soon.