[Dapper](https://github.com/StackExchange/dapper-dot-net) makes it really easy to load rows from a database into POCOs.

However, once you move beyond loading a handful of different types of objects with a single multi-mapping query, the code you need to write quickly becomes a lot more complex.

Step in Dapper.SimpleLoad...

Let's take the concept of a user within an organisation:

* A user in our putative organisation:

    * has one office phone number,

    * has one position (c.f., job title),

    * is a member of one or more departments,

    * and one or more teams,

    * and may have additional roles,

    * as well as a bunch of basic properties like `FirstName`, `LastName`, `Username`, `Email`, etc.


Furthermore:

* a User's roles are defined by their position and departments, as well as any additional roles they might be assigned,

* Office phone numbers can only be assigned to a single User,

* many users might hold the same position,

* whilst departments, teams, and roles all have many users.


So we can see that the relationship between users and office phone numbers is 1:1, whereas that between users and departments, teams, and roles are all M:N (i.e., many to many).

In a relational database system M:N relationships are modelled using link tables. So, for example, to link the User table to Departments, we might have a `Lnk_UserDepartment` table whose rows contain pairs of foreign key references to rows in `User` and `Department`.
This can be seen in Figure 1, below.

![Visualisation of partial user schema.](https://raw.githubusercontent.com/wiki/Paymentsense/Dapper.SimpleSave/images/UserSchema_Partial.png)

**Figure 1. Visualisation of partial user schema. (Right-click and Open Image in New Tab to view full sized version.)**

In code, however, we don't really want to be dealing with the hassle of link tables. Something more OO would be better:

```C#
    public class UserDao
    {
        ....
        public string FirstName { get; set; }
        public string LastName { get; set; }
        ...
        public OfficeNumberDao OfficeNumber { get; set; }
        ...
        public PositionDao Position { get; set; }
        public IList<DepartmentDao> Department { get; set; }
        public IList<RoleDao> AdditionalRoles { get; set; }
        public IList<TeamDao> Team { get; set; }
    }
```

Note the absence of anything resembling the modelling of link tables. Instead we use lists of objects, such as `Department`s, to link the user directly to the departments of which they're a member.

How can we easily load a complete representation of our users without writing a complex Dapper multi-mapping function and custom SQL query?

This is where Dapper.SimpleLoad comes in. It exists to:

* Simplify loading complex objects from the database,

* Quickly,

* Reliably,

* With minimal configuration,

And to allow us to make sensible design decisions both in our code and in our database schemas.

It means we can write code like this to load complex objects, like the user we've just been talking about:

```c#
var users = connection.AutoQuery<UserDao>(
    new [] {
        OfficeNumberDao,
        PositionDao,
        DepartmentDao,
        RoleDao,
        TeamDao
    },
    new { LastName = "Smith" }
);
```

The above will load all users whose last name is "Smith", along with their corresponding office phone numbers, positions, departments, roles, and teams.

We don't have to worry about writing either SQL or multi-mapping code. SimpleLoad can do both of those things for us.

It particularly exists for those who love the simplicity and control offered by Dapper but who want to write less code to load it. Likewise [[Dapper.SimpleSave|https://github.com/Paymentsense/Dapper.SimpleSave]] is for those who love Dapper but who'd prefer to avoid having to write complex code to save their objects.

To find out how to use SimpleLoad [[take a look at our first example|Loading-data-from-a-database]].