* [[Overview|Configuring-the-behaviour-of-Dapper.SimpleLoad-with-attributes#overview]]
* [[Attribute reference|Configuring-the-behaviour-of-Dapper.SimpleSave-with-attributes#attribute-reference]]
* [[Relationship cardinality attributes|Configuring-the-behaviour-of-Dapper.SimpleSave-with-attributes#relationship-cardinality-attributes]]
* [[Example|Configuring-the-behaviour-of-Dapper.SimpleSave-with-attributes#example]]

##Overview

The behaviour of Dapper.SimpleLoad is controlled by decorating your DAOs with attribute indicating, for example, which properties represent primary key columns, the cardinality of relationships between tables, the names of database tables and columns (where the latter need to be overridden), etc.

In future we may support alternative configuration mechanisms, such as wire-up, which would mean the types being saved don't need to know anything about Dapper.SimpleLoad. If this is particularly of interest to you, please [start a discussion](https://github.com/Paymentsense/Dapper.SimpleLoad/issues), or submit a pull request.

Most of these attributes are [shared with Dapper.SimpleSave](https://github.com/Paymentsense/Dapper.SimpleSave/wiki/Configuring-the-behaviour-of-Dapper.SimpleSave-with-attributes).

We also don't support convention based loading. Dapper.SimpleLoad was initially built to help us work with a database that was too complex for convention over configuration to be really helpful, since there would have been so many exceptions where some level of configuration would be needed. This doesn't mean that we wouldn't consider supporting convention over configuration in future, but it's not there at the moment. Again, if it's of interest to you please consider [submitting (or discussing) an issue](https://github.com/Paymentsense/Dapper.SimpleLoad/issues), [discussing it on our Google Group](https://groups.google.com/forum/#!forum/dappersimpleload-developers), or submit a pull request.

The only exception to this is the `[ManyToMany]` attribute, which does make some assumptions about how your link tables are structured.

Taking all of the above into account, the real art of using Dapper.SimpleLoad effectively comes in knowing how and when to use the different attributes.

##Attribute reference

As previously stated Dapper.SimpleLoad shares almost all its attributes with Dapper.SimpleSave, [so please refer to the Dapper.SimpleSave documentation for a full description](https://github.com/Paymentsense/Dapper.SimpleSave/wiki/Configuring-the-behaviour-of-Dapper.SimpleSave-with-attributes).

That being said, it does define one attribute of its own:

* **`[SimpleLoadIgnore]`** - mark any properties you don't want loaded from the database with this. For example, you might want to ignore any properties whose values are inferred or computed from the values of other properties.
