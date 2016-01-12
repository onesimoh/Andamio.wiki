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
