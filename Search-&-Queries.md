### Download from Nuget
https://docs.nuget.org/consume/package-manager-console

Install-Package Andamio.DAO


```c#
public class Program
{
    public static void Main()
    {
        DAO.Configuration.ConnectionStringSettings = DbConnectionStringSettings.FromName("PeopleDB");
        DAO.Configuration.CommandTimeout = 120;
        DAO.Configuration.EF.RegisterDbContext<PeopleDbContext>();

        SearchPeople(10, 1, region: "AN", height: 6.0);
        SearchPeople(10, 1, city: "Berlin");
        SearchPeople(10, 1, surname: "Brooks");
        SearchPeople(10, 1, country: "United Kingdom");
        SearchPeople(10, 1, gender: "Male");
    }

    public static People SearchPeople(int pageSize
        , int pageIndex
        , string name = null
        , string surname = null
        , string city = null
        , string country = null
        , string region = null
        , string gender = null
        , double? height = null)
    {
        var query = DAO.For<Person>().Query()
          .WhereIf(!name.IsNullOrBlank(), match => match.Name.StartsWith(name))
          .WhereIf(!surname.IsNullOrBlank(), match => match.Surname.StartsWith(surname))
          .WhereIf(!city.IsNullOrBlank(), match => match.City.StartsWith(city))
          .WhereIf(!country.IsNullOrBlank(), match => match.Country.StartsWith(country))
          .WhereIf(!region.IsNullOrBlank(), match => match.Region.StartsWith(region))
          .WhereIf(!gender.IsNullOrBlank(), match => match.Gender.Equals(gender))
          .WhereIf(height.HasValue, match => match.Height >= height);

        var pageSettings = new SearchPageSettings(pageSize: 10, pageIndex: 1);
        People people = DAO.For<Person>().Search(query
            , p => p.Surname
            , pageSettings);

        Console.WriteLine("Total-Count: {0}", pageSettings.TotalCount);
        Console.WriteLine("Index-Start: {0}", pageSettings.IndexStart);
        Console.WriteLine("Index-End: {0}", pageSettings.IndexEnd);
        Console.WriteLine("Page-Count: {0}", pageSettings.PageCount);
        Console.WriteLine("Skip: {0}", pageSettings.Skip);

        people.ForEach(person => Console.WriteLine(person.Name));

        return people;
    }
}
```

```c#
public sealed class PeopleMappings : EntityTypeConfiguration<Person>
{
    public PeopleMappings()
    {
        ToTable("People");

        HasKey(e => e.ID);

        Property(e => e.ID).IsRequired();
        Property(e => e.Name).IsRequired();
        Property(e => e.Surname).IsRequired();
        Property(e => e.City).IsRequired();
        Property(e => e.Country).IsRequired();
        Property(e => e.Region).IsRequired();
        Property(e => e.Age).IsRequired();
        Property(e => e.Gender).IsRequired();
        Property(e => e.Height).IsRequired();

        Ignore(e => e.IsModified);
        Ignore(e => e.IsReadFromDatabase);
        Ignore(e => e.IsSerializing);
    }
}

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
#region Collection
public partial class People : EntityCollection<Person, Guid>
{
    #region Constructors
    public People() : base()
    {
    }

    public People(IEnumerable<Person> people) : base(people)
    {
    }

    #endregion

    #region Conversion
    public static implicit operator People(List<Person> people)
    {
        return new People(people);
    }

    #endregion
}

#endregion


[DebuggerDisplay("{Name}")]
public partial class Person : SimpleKeyEntity<Guid>
{
    #region Constructor
    public Person() : base()
    {
    }

    #endregion

    #region Properties
    public string Name { get; set; }
    public string Surname { get; set; }
    public string City { get; set; }
    public string Country { get; set; }
    public string Region { get; set; }
    public int Age { get; set; }
    public string Gender { get; set; }
    public double Height { get; set; }

    #endregion
}
```

```c#
public partial class PeopleDbContext : DbContext
{
    #region Constructors
    public PeopleDbContext() : base()
    {
        Configuration.LazyLoadingEnabled = false;
        Configuration.AutoDetectChangesEnabled = false;
        Database.SetInitializer<MusicLabelContext>(null);
    }

    public PeopleDbContext(DbConnectionStringSettings connectionStringSettings) : this()
    {
        if (connectionStringSettings == null) throw new ArgumentNullException("connectionStringSettings");
        Database.Connection.ConnectionString = connectionStringSettings.ConnectionString;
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