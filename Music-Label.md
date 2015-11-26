```c#
public class Program
{
    public static void Main()
    {
        // Configuration
        DAO.Configuration.ConnectionStringSettings = DbConnectionStringSettings.FromName("MusicLabelDB");
        DAO.Configuration.CommandTimeout = 120;
        DAO.Configuration.EF.RegisterDbContext<MusicLabelContext>();

        // Add The Beatles
        Add_The_Beatles();

        // Replace Best for Starr
        Remove_Pete_Best_From_Band();
        Add_Ringo_Starr_To_Band();

        // Update 'Ringo Starr'
        Update_Ringo_Starr();

        // Add Albums
        Add_Albums();

        // Print The Beatles
        Print_The_Beatles();

        // Print The Albums
        Print_The_Albums();

        // Search Albums By Criteria
        Search_Albums_By_Criteria(title: null, releasedRange: DateRange.ParseString("1/1/1968-1/1/1970"));
        Search_Albums_By_Criteria(title: "Abbey");          
    }

    public static void Add_The_Beatles()
    {
        Band band = new Band("The Beatles");
        band.Artists.Add(new Artist("jlennon") { FullName = "John Lennon" });
        band.Artists.Add(new Artist("pmccartney") { FullName = "Paul McCartney" });
        band.Artists.Add(new Artist("gharrison") { FullName = "George Harrison" });
        band.Artists.Add(new Artist("pbest") { FullName = "Pete Best" });

        DAO.For<Band>().Upsert(band);
    }

    public static void Remove_Pete_Best_From_Band()
    {
        Band band = DAO.For<Band>().Single(match => match.Name == "The Beatles");
        band.Artists.Load();
        band.Artists.Remove(match => match.Mnemonic == "pbest");
        DAO.For<Band>().Upsert(band);            
    }

    public static void Add_Ringo_Starr_To_Band()
    {
        Band band = DAO.For<Band>().Single(match => match.Name == "The Beatles");
        band.Artists.Add(new Artist("rstarr") { FullName = "Ringo Star" });
        DAO.For<Band>().Upsert(band); 
    }

    public static void Update_Ringo_Starr()
    {
        Artist artist = DAO.For<Artist>().Single(match => match.Mnemonic == "rstarr");
        artist.FullName = "Ringo Starr";
        DAO.For<Artist>().Upsert(artist);
    }

    public static void Add_Albums()
    {
        Band band = DAO.For<Band>().Single(match => match.Name == "The Beatles");
        band.Albums.Add(new Album("Let It Be") { Released = DateTime.Parse("8 May 1970"), PeakChart = 1 });
        band.Albums.Add(new Album("Abbey Road") { Released = DateTime.Parse("26 September 1969"), PeakChart = 1 });
        band.Albums.Add(new Album("Yellow Submarine") { Released = DateTime.Parse("17 January 1969"), PeakChart = 3 });
        band.Albums.Add(new Album("The Beatles (White Album)") { Released = DateTime.Parse("22 November 1968"), PeakChart = 1 });

        DAO.For<Band>().Upsert(band);
    }

    public static void Print_The_Beatles()
    {
        Band band = DAO.For<Band>().Single(match => match.Name == "The Beatles");
        band.Artists.Load().ForEach(artist => Console.WriteLine(artist.FullName));
    }

    public static void Print_The_Albums()
    {
        Band band = DAO.For<Band>().Single(match => match.Name == "The Beatles");
        band.Albums.Load();
        if (band.Albums.IsLoadedOrAssigned)
        {
            band.Albums.ForEach(album => Console.WriteLine(album.Name));
        }
    }

    public static void Search_Albums_By_Criteria(string title = null, DateRange releasedRange = null)
    {
        var query = DAO.For<Album>().Query()
            .WhereIf(!title.IsNullOrBlank(), match => match.Name.StartsWith(title))
            .WhereIf(releasedRange != null && releasedRange.Start.HasValue, match => match.Released >= releasedRange.Start)
            .WhereIf(releasedRange != null && releasedRange.End.HasValue, match => match.Released <= releasedRange.End);

        var searchResults = DAO.For<Album>().Search(query, sort: album => album.Released);
        searchResults.ForEach(album => Console.WriteLine("Name: {0}, Released: {1:MM/dd/yyyy}", album.Name, album.Released));
    }    
}
```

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


public partial class MusicLabelContext : DbContext
{
    #region Constructors
    public MusicLabelContext() : base()
    {
        Configuration.LazyLoadingEnabled = false;
        Configuration.AutoDetectChangesEnabled = false;
        Database.SetInitializer<SampleDbContext>(null);
    }

    public MusicLabelContext(DbConnectionStringSettings connectionStringSettings) : this()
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
    }

    #endregion
}
```

```c#
public partial class BandsDAO : EFDaoBase<Band>
{
    #region Constructors
    public BandsDAO() : base()
    {
    }

    #endregion

    #region Upsert
    public override void Upsert(Band band)
    {
        if (band == null) throw new ArgumentNullException("band");

        using (TransactionWrapper transaction = TransactionWrapper.Create())
        {
            base.Upsert(band);

            // Albums
            if (band.Albums.IsLoadedOrAssigned)
            {
                DAO.For<Album>().SyncMany(band.Albums);
            }

            // Artists
            if (band.Artists.IsLoadedOrAssigned)
            {
                DAO.For<Band>().Entity(band).SyncManyToMany(e => e.Artists, cascadeDelete: true);
            }

            transaction.Complete();
        }
    }

    #endregion

    #region Delete
    public override void Delete(Band band)
    {
        if (band == null) throw new ArgumentNullException("band");

        using (TransactionWrapper transaction = TransactionWrapper.Create())
        {
            // Albums
            band.Albums.Load();
            band.Albums.DeleteAll();
            DAO.For<Album>().SyncMany(band.Albums);

            // Artists
            band.Artists.Load();
            band.Artists.DeleteAll();
            DAO.For<Band>().Entity(band).SyncManyToMany(e => e.Artists, cascadeDelete: true);

            base.Delete(band);

            transaction.Complete();
        }
    }

    #endregion
}


public partial class ArtistsDAO : EFDaoBase<Artist>
{
    #region Constructors
    public ArtistsDAO()
        : base()
    {
    }

    #endregion
}


public partial class AlbumsDAO : EFDaoBase<Album>
{
    #region Constructors
    public AlbumsDAO()
        : base()
    {
    }

    #endregion
}
```

```c#
#region Collection
[Serializable]
public partial class Albums : EntityCollection<Album, Guid>
{
    #region Constructors
    public Albums() : base()
    {
    }

    public Albums(IEnumerable<Album> albums) : base(albums)
    {
    }

    #endregion

    #region Conversion
    public static implicit operator Albums(List<Album> albums)
    {
        return new Albums(albums);
    }

    #endregion
}

#endregion


[DebuggerDisplay("{Name}")]
public partial class Album : SimpleKeyEntity<Guid>, IKeyedEntity
{
    #region Constructor
    public Album() : base()
    {
        Initialize();
    }

    public Album(string name) : this()
    {
        if (name.IsNullOrBlank()) throw new ArgumentNullException("name");
        Name = name;
    }

    #endregion

    #region Properties
    public Guid BandID { get; set; }
    public string Name { get; set; }
    public DateTime Released { get; set; }
    public int PeakChart { get; set; }        

    #endregion

    #region Band
    private readonly BandEntity _Band = new BandEntity();
    public BandEntity Band
    {
        get { return _Band; }
        set { _Band.AssignEntity(value); }
    }

    partial void OnBandLoad(object sender, EventArgs eventArgs);
    partial void OnBandAssigned(object sender, ItemEventArgs<Band> eventArgs);

    #endregion

    #region Initialization
	partial void OnInitialize();
    protected virtual void Initialize()
    {
        /*
            *  Band
            */
        _Band.Loaded += delegate(object sender, EventArgs eventArgs)
        {
            Band = DAO.For<Band>().WithKey(BandID);
            OnBandLoad(sender, eventArgs);
        };

        _Band.ValueAssigned += delegate(object sender, ItemEventArgs<Band> eventArgs)
        {
            Band entity = eventArgs.Item;
            BandID = entity.ID;
            OnBandAssigned(sender, eventArgs);
        };

        ID = Guid.NewGuid();
        OnInitialize();
    }

    #endregion

    #region KeyedEntity
    KeyedEntity _keyedEntity;
    public KeyedEntity EntityKey
    {
        get
        {
            if (_keyedEntity == null)
            { _keyedEntity = new KeyedEntity("Album", ID); }
            return _keyedEntity;
        }
    }

    #endregion	
}
```

```c#
#region Collection
[Serializable]
public partial class Artists : EntityCollection<Artist, Guid>
{
    #region Constructors
    public Artists() : base()
    {
    }

    public Artists(IEnumerable<Artist> artists) : base(artists)
    {
    }

    #endregion

    #region Conversion
    public static implicit operator Artists(List<Artist> artists)
    {
        return new Artists(artists);
    }

    #endregion
}

#endregion


[DebuggerDisplay("{FullName}")]
public partial class Artist : SimpleKeyEntity<Guid>, IKeyedEntity
{
    #region Constructor
    public Artist() : base()
    {
        Initialize();
    }

    public Artist(string mnemonic) : this()
    {
        if (mnemonic.IsNullOrBlank()) throw new ArgumentNullException("mnemonic");
        Mnemonic = mnemonic;
        FullName = mnemonic;
    }

    #endregion

    #region Properties
    public string Mnemonic { get; set; }
    public string FullName { get; set; }

    #endregion

    #region Bands
    private readonly Bands _Bands = new Bands();
    public Bands Bands
    {
        get { return _Bands; }
        set { _Bands.AssignCollection(value); }
    }

    partial void OnBandsLoad(object sender, EventArgs eventArgs);
    partial void OnBandsInserted(object sender, EntityCollectionEventArgs<Band> eventArgs);

    #endregion

    #region Initialization
	partial void OnInitialize();
    protected virtual void Initialize()
    {
        /*
            *  Bands
            */
        _Bands.Loaded += delegate(object sender, EventArgs eventArgs)
        {
            Bands = DAO.For<Artist>().Entity(this).GetRelated<Band>(e => e.Bands).ToList();
            OnBandsLoad(sender, eventArgs);
        };

        _Bands.ItemInserted += delegate(object sender, EntityCollectionEventArgs<Band> eventArgs)
        {
            OnBandsInserted(sender, eventArgs);
        };

        ID = Guid.NewGuid();
        OnInitialize();
    }

    #endregion

    #region KeyedEntity
    KeyedEntity _keyedEntity;
    public KeyedEntity EntityKey
    {
        get
        {
            if (_keyedEntity == null)
            { _keyedEntity = new KeyedEntity("Artist", ID); }
            return _keyedEntity;
        }
    }

    #endregion	
}
```

```c#
#region Collection
[Serializable]
public partial class Bands : EntityCollection<Band, Guid>
{
    #region Constructors
    public Bands() : base()
    {
    }

    public Bands(IEnumerable<Band> bands) : base(bands)
    {
    }

    #endregion

    #region Conversion
    public static implicit operator Bands(List<Band> bands)
    {
        return new Bands(bands);
    }

    #endregion
}

#endregion


#region Entity
[Serializable]
[System.ComponentModel.DataAnnotations.Schema.NotMapped]
public partial class BandEntity : Entity<Band, Guid>
{
    #region Constructors
    public BandEntity() : base()
    {
    }

    public BandEntity(Band entity) : base(entity)
    {
    }

    #endregion

    #region Conversion
    public static implicit operator BandEntity(Band entity)
    {
        return new BandEntity(entity);
    }

    public static implicit operator Band(BandEntity entity)
    {
        return entity.Value;
    }

    #endregion
}

#endregion

[DebuggerDisplay("{Name}")]
public partial class Band : SimpleKeyEntity<Guid>, IKeyedEntity
{
    #region Constructor
    public Band() : base()
    {
        Initialize();
    }

    public Band(string name) : this()
    {
        if (name.IsNullOrBlank()) throw new ArgumentNullException("name");
        Name = name;
    }

    #endregion

    #region Properties
    public string Name { get; set; }

    #endregion

    #region Albums
    private readonly Albums _Albums = new Albums();
    public Albums Albums
    {
        get { return _Albums; }
        set { _Albums.AssignCollection(value); }
    }

    partial void OnAlbumsLoad(object sender, EventArgs eventArgs);
    partial void OnAlbumsInserted(object sender, EntityCollectionEventArgs<Album> eventArgs);

    #endregion

    #region Artists
    private readonly Artists _Artists = new Artists();
    public Artists Artists
    {
        get { return _Artists; }
        set { _Artists.AssignCollection(value); }
    }

    partial void OnArtistsLoad(object sender, EventArgs eventArgs);
    partial void OnArtistsInserted(object sender, EntityCollectionEventArgs<Artist> eventArgs);

    #endregion

    #region Initialization
	partial void OnInitialize();
    protected virtual void Initialize()
    {            
        /*
			*  Albums
			*/
        _Albums.Loaded += delegate(object sender, EventArgs eventArgs)
        {
            Albums = DAO.For<Band>().Entity(this).GetRelated<Album>(e => e.Albums).ToList();
            OnAlbumsLoad(sender, eventArgs);
        };
        _Albums.ItemInserted += delegate(object sender, EntityCollectionEventArgs<Album> eventArgs)
        {
            Album album = eventArgs.Item;
            album.Band = this;
            OnAlbumsInserted(sender, eventArgs);
        };

        /*
			*  Artists
			*/
        _Artists.Loaded += delegate(object sender, EventArgs eventArgs)
        {
            Artists = DAO.For<Band>().Entity(this).GetRelated<Artist>(e => e.Artists).ToList();
            OnArtistsLoad(sender, eventArgs);
        };
        _Artists.ItemInserted += delegate(object sender, EntityCollectionEventArgs<Artist> eventArgs)
        {
            OnArtistsInserted(sender, eventArgs);
        };

        ID = Guid.NewGuid();
        OnInitialize();
    }

    #endregion

    #region KeyedEntity
    KeyedEntity _keyedEntity;
    public KeyedEntity EntityKey
    {
        get
        {
            if (_keyedEntity == null)
            { _keyedEntity = new KeyedEntity("Band", ID); }
            return _keyedEntity;
        }
    }

    #endregion	
}
```