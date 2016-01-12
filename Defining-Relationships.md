##Defining Relationships
Relationships that support the various cardinality types may be defined for the Domain Model. A single Entity may be associated to any number of other Entities usually in three different ways: *one-to-one, one-to-many, or many-to-many*. The various relationships between the Entities in our Domain Model then define the [Entity Relationship Model](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model).

By defining a Relationship you can load the Related Entities, interrogate whether the Related Entities have been Loaded or Assigned, and manage and traverse through the Related Entities in both directions returning an Entity Reference if the multiplicity is *anything?-to-one* or a Collection if the multiplicity is *anything?-to-many*.

*The code excerpts below are based on the Music Label example.*

_For more details see [[Music Label]] section under Samples._

###Many-to-Many
Andamio.DAO encourages the use of *type-safe* collections. In the long term this approach will allow for greater flexibility and consistency across your code base. 

The following example illustrates how how to create a *one-to-many* relationship:
We start by defining a type-safe collection. Note, how these collections derive from **EntityCollection<>**. **EntityCollection<>** provides functionality that allows you to interrogate the state of the collection to determined if it has already been Loaded or assigned before.

```c#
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
```

We then can establish the *many-to-many* relationship between Bands and Artists. Note how upon Loading the collection the following piece of code will execute retrieving the Artists related to the current Band.

```c#
Artists = DAO.For<Band>(this).Related<Artist>(e => e.Artists).ToList()
```
```c#
public partial class Band : SimpleKeyEntity<Guid>
{
    #region Constructor
    public Band() : base()
    {
        Initialize();
    }

    #endregion

    #region Artists
    private readonly Artists _Artists = new Artists();
    public Artists Artists
    {
        get { return _Artists; }
        set { _Artists.AssignCollection(value); }
    }

    #endregion

    #region Initialization
    protected virtual void Initialize()
    {            
        _Artists.Loaded += delegate(object sender, EventArgs eventArgs)
        {
            Artists = DAO.For<Band>(this).Related<Artist>(e => e.Artists).ToList();
        };
    }

    #endregion 
}
```

We can then produce code that interrogates whether the list of Artists for a specific band have been Loaded, otherwise Load the list and proceed to iterate through the Collection.
```c#
if (!band.Artists.IsLoadedOrAssigned)
{
    band.Artists.Load();
}

band.Artists.ForEach(artist => Console.WriteLine(artist.FullName));
```

###One-To-Many
*one-to-many* Relationships are defined similarly to *many-to-many*. In this example we establish the relationship between a Band and Albums. Notice how we define a type-safe collection as well.

```c#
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
```

As in the previous example we then proceed to establish the Relationship. Note how we may optionally provide *partial methods* that we call upon loading the Related Entities or when Inserting a new Album into the *type-safe* Collection. 
Upon Inserting new Items in the Collection we assign the parent Entity which allows the code to navigate upwards in the association graph.

```c#
public partial class Band : SimpleKeyEntity<Guid>
{
    #region Constructor
    public Band() : base()
    {
        Initialize();
    }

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

    #region Initialization
    protected virtual void Initialize()
    {            
        _Albums.Loaded += (sender, eventArgs) =>
        {
            Albums = DAO.For<Band>(this).Related<Album>(e => e.Albums).ToList();
            OnAlbumsLoad(sender, eventArgs);
        };
        _Albums.ItemInserted += (sender, eventArgs) =>
        {
            Album album = eventArgs.Item;
            album.Band = this;
            OnAlbumsInserted(sender, eventArgs);
        };
    }

    #endregion 
}
```

###Anything?-To-One
In an *anything?-to-one* type of Relationship we are not concerned with Loading a Collection but instead we are loading a related Entity. Cases like these may involve establishing a strictly *one-to-one* relationship between two Entities or a *child-to-parent* Relationship.

The example below establishes a Relationship between the Band associated with a specific Album. In this case we can traverse the domain graph upwards and obtain the parent Entity, in this case the Band, for the child, in this case the Album.

Notice how we define a BandEntity that inherits from **Entity<>**, similarly to EntityCollection, **Entity<>** provides functionality that allows you to interrogate the state of a Related Entity to determined if it has already been Loaded or assigned before.

```c#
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
```

```c#
public partial class Album : SimpleKeyEntity<Guid>
{
    #region Constructor
    public Album() : base()
    {
        Initialize();
    }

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
        _Band.Loaded += (sender, eventArgs) =>
        {
            Band = DAO.For<Band>().WithKey(BandID);
            OnBandLoad(sender, eventArgs);
        };
        _Band.ValueAssigned += (sender, eventArgs) =>
        {
            Band entity = eventArgs.Item;
            BandID = entity.ID;
            OnBandAssigned(sender, eventArgs);
        };

        OnInitialize();
    }

    #endregion
}
```

We can now produce code as follows:

```c#
Album album = DAO.For<Album>().Single(match => match.Name == "Let It Be");
album.Band.Load();
if (album.Band.HasValue)
{
    Band band = album.Band;
    Console.WriteLine("Band: {0}", band.Name);
}
```

```c#
Band band;
if (!album.Band.IsLoadedOrAssigned)
{
    band = album.Band.LoadAndGetValue();
}
else
{
    band = album.Band;
}
            
if (band != null)
{
    Console.WriteLine("Band: {0}", band.Name);
}
```

[Next - Configuration >>](Configuration)