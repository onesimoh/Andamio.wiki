```c#
public sealed class AlbumMappings : EntityTypeConfiguration<Album>
{
    #region Constructor
    public AlbumMappings()
    {
        ToTable("Albums");

        HasKey(e => e.ID);
        Property(e => e.ID).IsRequired();
        Property(e => e.BandID).IsRequired();
        Property(e => e.Name).IsRequired();
        Property(e => e.Released).IsRequired();
        Property(e => e.PeakChart).IsRequired();

        Ignore(e => e.IsModified);
        Ignore(e => e.IsReadFromDatabase);
        Ignore(e => e.IsSerializing);
    }

    #endregion
}


public sealed class ArtistMappings : EntityTypeConfiguration<Artist>
{
    #region Constructor
    public ArtistMappings()
    {
        ToTable("Artists");

        HasKey(e => e.ID);
        Property(e => e.ID).IsRequired();
        Property(e => e.Mnemonic).IsRequired();
        Property(e => e.FullName).IsRequired();

        Ignore(e => e.IsModified);
        Ignore(e => e.IsReadFromDatabase);
        Ignore(e => e.IsSerializing);
    }

    #endregion
}


public sealed class BandMappings : EntityTypeConfiguration<Band>
{
    #region Constructor
    public BandMappings()
    {
        ToTable("Bands");

        HasKey(e => e.ID);
        Property(e => e.ID).IsRequired();
        Property(e => e.Name).IsRequired();

        HasMany(e => e.Albums).WithRequired().HasForeignKey(e => e.BandID);

        HasMany(e => e.Artists).WithMany(e => e.Bands)
            .Map(map => map.ToTable("BandArtists")
                .MapLeftKey("BandID")
                .MapRightKey("ArtistID"));

        Ignore(e => e.IsModified);
        Ignore(e => e.IsReadFromDatabase);
        Ignore(e => e.IsSerializing);
    }

    #endregion
}


public partial class SampleDbContext : DbContext
{
    #region Constructors
    public SampleDbContext() : base()
    {
        Configuration.LazyLoadingEnabled = false;
        Configuration.AutoDetectChangesEnabled = false;
        Database.SetInitializer<SampleDbContext>(null);
    }

    public SampleDbContext(DbConnectionStringSettings connectionStringSettings) : this()
    {
        if (connectionStringSettings == null) throw new ArgumentNullException("connectionStringSettings");
        Database.Connection.ConnectionString = connectionStringSettings.ConnectionString;
    }

    #endregion

    #region Model Builder
    protected override void OnModelCreating(DbModelBuilder modelBuilder)
    {
        modelBuilder.Configurations.Add<Band>(new BandMappings());
        modelBuilder.Configurations.Add<Artist>(new ArtistMappings());
        modelBuilder.Configurations.Add<Album>(new AlbumMappings());

        base.OnModelCreating(modelBuilder);

        //modelBuilder.Configurations.Add<Person>(new PeopleMappings());
                        
    }

    #endregion
}
```