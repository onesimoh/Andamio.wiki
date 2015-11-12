```c#
public class Main
{
	public static void Main()
	{
		// Add The Beatles
		Add_The_Beatles();

		// Replace Best for Starr
		Replace_Best();

		// Update 'Ringo Starr'
		Update_Ringo_Starr()

		// Add Albums
		Add_Albums();

		// Print The Beatles
		Print_The_Beatles();

		// Print The Albums
		Print_The_Albums();
	}

	public static void Add_The_Beatles()
	{
		Band band = new Band("The Beatles");
		band.Artists.Add(new Artist("jlennon") { FullName = "John Lennon"});
		band.Artists.Add(new Artist("pmccartney") { FullName = "Paul McCartney"});
		band.Artists.Add(new Artist("gharrison") { FullName = "George Harrison"});
		band.Artists.Add(new Artist("pbest") { FullName = "Pete Best"});		

		DAO.For<Band>().Upsert(band);
	}

	public static void Replace_Best_For_Starr()
	{
		Artist artist = DAO.For<Artist>().Single(match => match.UserName == "pbest");
		DAO.For<Artist>().Delete(artist);

		Band band = DAO.For<Band>().Single(match => match.Name == "The Beatles");
		band.Artists.Add(new Artist("rstarr") { FullName = "Ringo Star"});
		DAO.For<Artist>().Upsert(artist);
	}

	public static void Update_Ringo_Starr()
	{
		Artist artist = DAO.For<Artist>().Single(match => match.UserName == "rstarr");
		artist.FullName = "Ringo Starr";
		DAO.For<Artist>().Upsert(artist);
	}

	public static void Add_Albums()
	{
		Band band = DAO.For<Band>().Single(match => match.Name == "The Beatles");
		band.Albums.Add(new Album("Let It Be") { Released = DateTime.Parse("8 May 1970"), PeakChart = 1});
		band.Albums.Add(new Album("Abbey Road") { Released = DateTime.Parse("26 September 1969"), PeakChart = 1});
		band.Albums.Add(new Album("Yellow Submarine") { Released = DateTime.Parse("17 January 1969"), PeakChart = 3});
		band.Albums.Add(new Album("The Beatles (White Album)") { Released = DateTime.Parse("22 November 1968"), PeakChart = 1});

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
}

