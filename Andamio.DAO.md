Andamio.DAO is based on the [Data Access Objects (DAO)](http://en.wikipedia.org/wiki/Data_access_object) pattern and it provides an abstraction over data manipulation to handle all SCRUDL operations in a Fluent approach in a manner that subscribes to the [Single Responsibility Principle](http://en.wikipedia.org/wiki/Single_responsibility_principle), which helps eliminate some of the guessing that may take place when deciding where to implement certain functionality by defining clear [Separation of Concerns (SoC)](http://en.wikipedia.org/wiki/Separation_of_concerns). 

Each Table or View in the database is mapped to a Data Entity in the Domain Model that describes the attributes and relationships defined in the Data Model. The Data Entity is exclusively managed by the DAO where each DAO is responsible for one and only one Entity in the Domain Model which in turn is mapped to one and only one Table or View in the Data Model. 

[Entities and the Domain Model](http://en.wikipedia.org/wiki/Entity-relationship_diagram), the Entities defined in the Domain Model should provide a direct mapping to each defined Table and View in the Data Model. The fields Entities should map to each Table Column for the table in the database, entities should also provide access to the various complex relationships that may exist between the Entities, for example for 1..1, 1..*, *..* .

Andamio.DAO is designed to support all types of data cardinality, relationships can be established as one-to-one, one-to-many, or many-to-many. In addition, the state of a particular relationship may be interrogated to determine if it might be stale and needs reloading or if it needs to be retrieved from storage.

### Install
```
PM> Install-Package Andamio.DAO
```
For instructions on using NuGet see this [Tutorial](https://docs.nuget.org/consume/package-manager-console).

### Basic Functionality

**Retrieving all Entities**
```c#
DAO.For<Person>().All()
```
**Retrieving a group of entities based on a predicate**
```c#
DAO.For<Person>().Many(match => match.Age > 21);
```
**Retrieving a single entity based on a predicate**
```c#
DAO.For<Person>().Single(match => match.Surname == “Daniels”);
```
**Retrieving an entity for a given Key**
```c#
DAO.For<Person>().WithKey(Guid.Parse("8EDF03C9-5A73-BAD0-90ED-AAC539368363"));
```
**Retrieving related Entities**
```c#
DAO.For<Person>(person).Related<Person>(e => e.Family);
```
*See section on [Defining Relationships](/onesimoh/Andamio/wiki/Andamio.DAO#defining-relationships) for more details.*

**Deleting an entity**
```c#
DAO.For<Person>().Delete(person)
```
_For more details see [[Get Started]] section under Samples._


## Query construction and searches
Andamio.DAO allows you to build a data query from specified criteria. This functionality can be leveraged to provide advanced search capabilities in your code. Query construction will also allow for pagination and provide all the calculations for you regarding total number of pages and total results.

```c#
var query = DAO.For<Person>().Query()
   .WhereIf(!name.IsNullOrBlank(), match => match.Name.StartsWith(name))
   .WhereIf(!surname.IsNullOrBlank(), match => match.Surname.StartsWith(surname))
   .WhereIf(!city.IsNullOrBlank(), match => match.City.StartsWith(city))
   .WhereIf(!country.IsNullOrBlank(), match => match.Country.StartsWith(country))
   .WhereIf(!region.IsNullOrBlank(), match => match.Region.StartsWith(region))
   .WhereIf(!gender.IsNullOrBlank(), match => match.Gender.Equals(gender))
   .WhereIf(height.HasValue, match => match.Height >= height);

var pageSettings = new SearchPageSettings(pageSize: 10, pageIndex: 1);
People people = DAO.For<Person>().Search(query, p => p.Surname, pageSettings);

Console.WriteLine("Total-Count: {0}", pageSettings.TotalCount);
Console.WriteLine("Index-Start: {0}", pageSettings.IndexStart);
Console.WriteLine("Index-End: {0}", pageSettings.IndexEnd);
Console.WriteLine("Page-Count: {0}", pageSettings.PageCount);
Console.WriteLine("Skip: {0}", pageSettings.Skip);

people.ForEach(person => Console.WriteLine(person.Name));
```
_For more details see [[Search & Queries]] section under Samples._

## Configuration
In this section we'll demonstrate various ways to configure the DAOs either globally or specifically for each Entity. Various techniques are outlined and contrasted.

### Simple Configuration
In this example the database connection string is resolved during **DbContext** instantiation based on name provided on the configuration file. While this approach is not as flexible and perhaps not recommended for serious applications it provides a simple example to illustrate some basic aspects of the Framework.

*It is worthwhile mentioning that this approach may be extended further by providing a custom Configuration Section that can reference the name of the database connection. This technique will let you achieve a higher degree of flexibility as you will be able to change the name of the connection string without having to recompile the code.*

The **DbContext** can be auto-resolved if only one is available for the executing assembly. In this case the **DbContext** is auto-resolved during execution.

```c#
public class SampleDbContext : DbContext
{
    #region Constructors
    public SampleDbContext() : base()
    {
        Configuration.LazyLoadingEnabled = false;
        Configuration.AutoDetectChangesEnabled = false;
        Database.SetInitializer<SampleDbContext>(null);
        var settings = DbConnectionStringSettings.FromName(Connection Name)
        Database.Connection.ConnectionString = settings.ConnectionString;
    }

    #endregion

    #region Model Builder
    protected override void OnModelCreating(DbModelBuilder modelBuilder)
    {
        modelBuilder.Configurations.Add<Person>(new PeopleMappings());        
        base.OnModelCreating(modelBuilder);
    }

    #endregion
}

```

```c#
public partial class PeopleDAO : EFDaoBase<Person>
{
    #region Constructors
    public PeopleDAO() : base()
    {
    }

    #endregion
}
```

```c#
var people = DAO.For<Person>().Many(match => match.City == "Berlin" 
    && match.Surname == "Beasley");
```

### Global Connection Settings
This example provides a higher degree of flexibility by allowing you to specify the connection globally for all DAO’s. This approach is in fact very pragmatic, if nothing else, it’s not unusual for applications of medium to large complexity to have various connections references. However, this particular approach illustrates what I consider to be a very practical use case where only once connection for the application is required. If it’s common to come across applications that require several database connections. It is also not unusual to find applications where one database connection should suffice. In this case, this approach will most likely work just fine.

```c#
DAO.Configuration.ConnectionStringSettings = DbConnectionStringSettings.FromName(Connection Name);
DAO.Configuration.CommandTimeout = 120;
```

```c#
public class SampleDbContext : DbContext
{
    #region Constructors
    public SampleDbContext() : base()
    {
        Configuration.LazyLoadingEnabled = false;
        Configuration.AutoDetectChangesEnabled = false;
        Database.SetInitializer<SampleDbContext>(null);
    }

    #endregion

    #region Model Builder
    protected override void OnModelCreating(DbModelBuilder modelBuilder)
    {
        modelBuilder.Configurations.Add<Person>(new PeopleMappings());        
        base.OnModelCreating(modelBuilder);
    }

    #endregion
}

```

```c#
var people = DAO.For<Person>().Many(match => match.Country == "Australia");
```

### Registering the DbContext
In this example we will see how the **DbContext** can be registered globally for a particular all DAOs. This is necessary if multiple **DbContext** objects are available for the executing assembly and as a result it cannot be auto-resolved. This approach will be required in scenarios where multiple **DbContext** objects are declared in a single assembly. Using this configuration technique you will be able to explicitly register the desired **DbContext** to be resolved at run-time.

```c#
DAO.Configuration.CommandTimeout = 120;
DAO.Configuration.EF.RegisterDbContext<SampleDbContext>();
```

```c#
var settings = DbConnectionStringSettings.FromName(Connection Name);
DAO.Configuration.EF.RegisterDbContext(() => new SampleDbContext(settings));
```

```c#
public class SampleDbContext : DbContext
{
    #region Constructors
    public SampleDbContext() : base()
    {
        Configuration.LazyLoadingEnabled = false;
        Configuration.AutoDetectChangesEnabled = false;
        Database.SetInitializer<SampleDbContext>(null);
    }

    public SampleDbContext(DbConnectionStringSettings settings) : this()
    {
        if (settings == null) throw new ArgumentNullException("settings");
        Database.Connection.ConnectionString = settings.ConnectionString;
    }

    #endregion

    #region Model Builder
    protected override void OnModelCreating(DbModelBuilder modelBuilder)
    {
        modelBuilder.Configurations.Add<Person>(new PeopleMappings());        
        base.OnModelCreating(modelBuilder);
    }

    #endregion
}
```

### Bind Entity to DAO
With this approach you may configure each individual entity to a DAO. In this example we bind **Person** to an instance of **PeopleDAO**, notice how the **DbContext** resolver method is passed in the constructor of the DAO. The basic idea in this example is that you can construct an instance of a DAO in whichever way you need. You may pass parameters in the constructor of the DAO to instantiate the class or you may provide them as Property values, as in the next example.

_It is perhaps worthwhile mentioning that this approach creates a very strict dependency between the DAO and the **DbContext** that may not be very desirable. **DbContext** is a construct specific to Entity Framework and not general to other ORM Frameworks in .NET; therefore it cannot be properly injected using [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) techniques._

```c#
var settings = DbConnectionStringSettings.FromName(Connection Name);
DAO.Configuration.For<Person>().BindTo(new PeopleDAO(() => new SampleDbContext(settings)));
```

```c#
public partial class PeopleDAO : EFDaoBase<Person>
{
    #region Constructors
    public PeopleDAO() : base()
    {
    }

    public PeopleDAO(Func<DbContext> contextResolver)
        : base(contextResolver)
    {
    }
    #endregion
}
```

On the other hand, in this example the strict dependency to **DbContext** is eliminated and instead the **DbContext** is registered globally while the Connection String settings are provided as a property value to **PeopleDAO**.

```c#
DAO.Configuration.EF.RegisterDbContext<SampleDbContext>();
var settings = DbConnectionStringSettings.FromName(Connection Name);
DAO.Configuration.For<Person>().BindTo(new PeopleDAO() { ConnectionStringSettings = settings });
```

```c#
public partial class PeopleDAO : EFDaoBase<Person>
{
    #region Constructors
    public PeopleDAO() : base()
    {
    }

    #endregion
}
```

In this other example we achieve similar result by providing the generic type of the desired DAO and the Connection String settings as a method parameter of the DAO Binding method.

```c#
DAO.Configuration.EF.RegisterDbContext<SampleDbContext>();
var settings = DbConnectionStringSettings.FromName(Connection Name);
DAO.Configuration.For<Person>().BindTo<PeopleDAO>(settings);
```


