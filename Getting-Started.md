We wanted to make using Dapper.SimpleLoad similar to using Dapper so, just like Dapper's API, you load objects by calling extension methods on IDbConnection.

Here's what you need to do to get up and running:

1. Add the [[Dapper.SimpleLoad Nuget package|https://www.nuget.org/packages/Dapper.SimpleLoad]] to your solution, and include it in any projects where you need to use it. The easiest way to do this is via the [[Package Manager Dialog in Visual Studio 2013 or 2015|http://docs.nuget.org/consume/package-manager-dialog]]. To get to this, right-click your solution in **Solution Explorer**, then click **Manage Nuget Packages for Solution**.

![Visual Studio Nuget package manager dialogs](images/NugetInstall.png)

   This will also install the Dapper.SimpleSave and Dapper packages, if they are not already installed.

2. Import the Dapper.SimpleLoad namespace in any source files where you want to use Dapper.SimpleLoad.

3. Decorate any DAOs or other objects you want to save to the database with appropriate [[SimpleLoad attributes|Configuring-the-behaviour-of-Dapper.SimpleLoad-with-attributes]]. [[Take a look at our first example|Loading-data-from-a-database]] to get you started.

4. Call extension methods on IDbConnection to load objects. We provide various `AutoQuery<T ...>`, and `CustomQuery<T ...>` methods. Check out the [[extension method reference|Extension-method-reference]] for more information.
