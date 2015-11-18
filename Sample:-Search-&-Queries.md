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