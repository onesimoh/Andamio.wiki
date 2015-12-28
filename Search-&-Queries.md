**Step 1**

Create a C# Console Application and Download **Andamio.DAO** from NuGet. For instructions on using NuGet see this [Tutorial](https://docs.nuget.org/consume/package-manager-console).
```
PM> Install-Package Andamio.DAO
```


**Step 2**

Run the following SQL Script against your database.
```sql
CREATE TABLE [dbo].[People] (
    [ID] uniqueidentifier NOT NULL,
    [Name] varchar(25) NOT NULL,
    [Surname] varchar(25) NOT NULL,
    [City] varchar(25) NOT NULL,
    [Country] varchar(25) NOT NULL,
    [Region] varchar(25) NOT NULL,
    [Age] int NOT NULL,
    [Gender] varchar(20) NOT NULL,
    [Height] float NOT NULL,
    PRIMARY KEY ([ID])
)
GO

INSERT INTO [dbo].[People]([ID], [Name], [Surname], [City], [Country], [Region], [Age], [Gender], [Height]) VALUES
('8EDF03C9-5A73-BAD0-90ED-AAC539368363','Imelda','Waters','Lauder','United Kingdom','BE',27,'Female',4.8),
('A0E1E0AF-396F-B57C-7925-D148B6208400','Faith','Contreras','Katowice','New Zealand','SL',48,'Female',5.0),
('0396F32D-FD56-BCB3-25AD-6376E1447AE2','Hiroko','Velazquez','Midlands','Eritrea','Ontario',49,'Female',5.5),
('A3125B4C-ABF9-F6DB-D83A-90CB478F5AB0','Winifred','Ochoa','Berlin','Bangladesh','Berlin',22,'Female',6.0),
('9BD403A3-0A23-D550-5EB8-07C71C13381A','Karleigh','Cotton','Berlin','Afghanistan','Berlin',33,'Female',6.2),
('5561C933-2C86-D35F-10D8-713C0BD0EAEF','Paloma','Miranda','Vienna','Fiji','Vienna',37,'Female',4.8),
('737F0C88-26BB-9EE8-68C4-26157457F5A6','Breanna','Barnett','Sete Lagoas','Martinique','Minas Gerais',24,'Female',5.0),
('0F04B0C2-DED3-3409-B933-5396F92F8215','Ulla','Park','Swan','Palau','Western Australia',18,'Female',5.5),
('38F87E66-8ECA-EBE6-C7D2-A0FDE099576A','Clio','Ryan','Bethune','Tonga','Nord-Pas-de-Calais',61,'Female',6.0),
('FC407964-769B-A991-A434-17972A8D86BF','Teagan','Dickerson','Annapolis County','Wallis and Futuna','NS',57,'Female',6.2),
('B9B539AC-AC08-BD26-7580-71E25001142B','Ann','Hall','Langenburg','Egypt','SK',43,'Female',4.8),
('A6567425-E1DC-8E35-C639-3EDA6679F915','Cathleen','Chase','İslahiye','Iran','Gaz',38,'Female',5.0),
('52F32620-2B74-E700-5FD1-FD8C56C73745','Ria','Brooks','Sitapur','Uganda','Uttar Pradesh',33,'Female',5.5),
('89CC572C-681C-2201-BE1E-108FEA6D2269','Ima','Daniels','Koszalin','Papua New Guinea','ZP',26,'Female',6.0),
('8772AE59-0E84-8525-69A7-A5D96C063D48','Doris','Wolf','San Giovanni la Punta','Cayman Islands','Sicilia',59,'Female',6.2),
('903A38BF-C1C2-F039-FE4A-F32D3693DC7C','Cecilia','Berg','Torno','Kyrgyzstan','LOM',22,'Female',4.8),
('474C0E31-CA0D-34DB-5CEE-D6EBCA042DF8','Melanie','Herman','Cartagena','Gabon','MU',53,'Female',5.0),
('9CB2C7E7-E7E8-DEF3-F139-E59A7BED0BB8','Leigh','Goodman','Sciacca','Australia','Sicilia',53,'Female',5.5),
('9FFE1B57-4AEC-C198-A030-8947D2E65EC7','Sage','Small','Kirkland','United States','QC',42,'Female',6.0),
('62C9BEE2-A21C-5226-3AB4-1EB0F05A9DBA','Sophia','Todd','Linton','Guinea-Bissau','Cambridgeshire',44,'Female',6.2),
('0FEA1E17-AB79-35BB-8035-437E56B7279C','Keelie','Hester','Pudukkottai','Burkina Faso','TN',26,'Female',4.8),
('C36DFAD6-766A-3375-E0A0-3764E786E6F6','Gemma','Clarke','Rangiora','Chile','South Island',65,'Female',5.0),
('A82711EC-65D8-7D08-9C82-E7BAA9E200A2','Jescie','Bray','Nizip','Bolivia','Gaziantep',40,'Female',5.5),
('CCE958F0-351A-2097-5F9E-79A7C268FB7D','Leigh','Brooks','Etterbeek','Guatemala','BU',62,'Female',6.0),
('DB849A46-D4A1-4221-FEE7-7C95BA748385','Abigail','Herrera','Nieuwerkerken','Tajikistan','OV',51,'Female',6.2),
('F4FC44E6-D914-4F0C-8945-215D4036F321','Ferdinand','Espinoza','Stargard Szczecinski','Iran','Zachodniopomorskie',55,'Male',4.8),
('85C05EB5-C4F2-1899-1FB8-D7D168F5D9AD','Blaze','Lamb','Columbia','United Kingdom','Missouri',65,'Male',5.0),
('E332981B-9182-EBA8-6952-AD903A5CDC70','Sawyer','Schwartz','Dutse','Virgin Islands','JI',62,'Male',5.5),
('E1DED18B-AB45-FD33-B021-DC83C4951ACC','Peter','Sosa','Booischot','Gambia','AN',43,'Male',6.0),
('99DFE81E-5C79-E68C-D7DF-BDEF65BCB7CC','Nasim','Reilly','Galway','Panama','Connacht',42,'Male',6.2),
('DB01FACD-DBDF-A2B5-F404-1DC13218643A','Mason','Chase','Tulsa','Seychelles','Oklahoma',56,'Male',6.5),
('68E7F3A7-4E29-F1B8-E92B-7C3485171FFA','Rajah','Bullock','San Miguel','Kyrgyzstan','SJ',58,'Male',4.8),
('383497CF-C66D-F348-EB95-D3661AEDC745','Kennan','Wolfe','Grobbendonk','Finland','Antwerpen',28,'Male',5.0),
('0E3CAF92-CD83-1F7E-066D-B4D5F3D1620D','Derek','Vaughan','Belfort','Yemen','Franche-Comte',37,'Male',5.5),
('22D22B6E-7DF0-5905-5FED-BCD4555F7045','Harding','Oneil','Hamilton','Bonaire-Sint Eustatius','NI',42,'Male',6.0),
('DB6F6386-B007-3C33-93D3-23F6218FA217','Rafael','Harrington','Bozeman','Korea, North','MT',28,'Male',6.2),
('9ECB2FC0-F058-6275-D82F-D9E876DB0955','Coby','Hamilton','Vienna','El Salvador','Wie',60,'Male',6.5),
('34114066-DB83-CBCB-EF12-82BB6B7B99E0','Harlan','Powell','Bedollo','Israel','Trentino',51,'Male',4.8),
('13969A9D-23C7-D676-C71E-57587704BAC6','Zachary','Howe','Hereford','Guinea-Bissau','HE',56,'Male',5.0),
('65D918BD-9FB1-A7D0-0345-5CE2FB4B4CD9','Lester','Stout','San Isidro','Latvia','SJ',35,'Male',5.5),
('397A7883-C870-77F3-DD9E-1CC656BD5A5E','Chandler','Santana','Rivire-du-Loup','Tuvalu','Quebec',52,'Male',6.0),
('A8CF853A-1592-4DD9-517D-2973033978E6','Amal','Chan','Birecik','Ireland','Sa',45,'Male',6.2),
('B22899D3-4F4C-F878-7FF4-888936D44D0A','Ian','Barr','Granada','Wallis and Futuna','AN',25,'Male',6.5),
('4F159A1A-2499-2430-778E-291ED9F26658','Graiden','Sexton','Oelegem','Malawi','AN',20,'Male',4.8),
('6D16F526-5CB3-421F-DC15-83685327C1E8','George','Shepherd','Palma de Mallorca','Aland Islands','Illes Balears',23,'Male',5.0),
('02CE8345-4587-259B-5A2C-87422B139753','Len','Franco','Quesada','Bouvet Island','A',23,'Male',5.5),
('9EE13882-13C3-C12F-639B-D306B6A95F07','Steel','Beasley','Berlin','Antarctica','BE',37,'Male',6.0),
('502C66BB-C63B-8E97-27E6-AE8F528FDF47','Zachary','Schneider','Nizamabad','Colombia','Andhra Pradesh',55,'Male',6.2),
('6432E1CE-E468-BCA6-223B-318B59BF4F1A','Lyle','Santana','Drancy','Burundi','Ile-de-France',53,'Male',6.5),
('4F3401EC-31D2-4707-7072-6C7228CC3CE0','Lewis','Mcmillan','Alwar','Serbia','Rajasthan',61,'Male',4.8)
GO
```


**Step 3**

Replace App.config with the following Xml configuration. Make sure to replace ***source*** and ***database*** with your SQL Server instance and database respectively.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="entityFramework" type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
  </configSections>
  <connectionStrings>
    <clear />    
    <add name="PeopleDB" connectionString="Data Source=<source>;Initial Catalog=<database>;Integrated Security=SSPI;Persist Security Info=false" providerName="System.Data.SqlClient" />
  </connectionStrings>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5.1" />
  </startup>
  <entityFramework>
    <defaultConnectionFactory type="System.Data.Entity.Infrastructure.SqlConnectionFactory, EntityFramework" />
    <providers>
      <provider invariantName="System.Data.SqlClient" type="System.Data.Entity.SqlServer.SqlProviderServices, EntityFramework.SqlServer" />
    </providers>
  </entityFramework>
</configuration>
```



**Step 4**

Add a new .cs file named **PeopleDbContext.cs** and add the following code.

```c#
using System;
using System.Data.Entity;
using System.Data.Entity.ModelConfiguration;
using Andamio.Data.Access;

namespace <your namespace>
{
    #region DbContext
    public partial class PeopleDbContext : DbContext
    {
        #region Constructors
        public PeopleDbContext() : base()
        {
            Configuration.LazyLoadingEnabled = false;
            Configuration.AutoDetectChangesEnabled = false;
            Database.SetInitializer<PeopleDbContext>(null);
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

    #endregion


    #region Mappings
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

    #endregion


    #region DAO
    public partial class PeopleDAO : EFDaoBase<Person>
    {
        #region Constructors
        public PeopleDAO() : base()
        {
        }

        #endregion
    }

    #endregion
}

```


**Step 5**

Add a .cs file named **Person.cs** and add the following code.

```c#
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using Andamio.Data.Entities;

namespace <your namespace>
{
    #region Collection
    public partial class People : EntityCollection<Person, Guid>
    {
        #region Constructors
        public People() : base()
        {
        }

        public People(IEnumerable<Person> people)
            : base(people)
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
}

```


**Step 6**

Add the following code inside **Program.cs**.
```c#
using System;
using System.Linq;
using Andamio.Data.Access;

namespace <your namespace>
{
    class Program
    {
        static void Main(string[] args)
        {
            DAO.Configuration.CommandTimeout = 120;
            var connectionString = DbConnectionStringSettings.FromName("PeopleDB");
            DAO.Configuration.EF.RegisterDbContext<PeopleDbContext>(connectionString);

            SearchPeople(pageSize: 10, pageIndex: 1, region: "AN", height: 6.0);
            SearchPeople(pageSize: 10, pageIndex: 1, city: "Berlin");
            SearchPeople(pageSize: 10, pageIndex: 1, surname: "Brooks");
            SearchPeople(pageSize: 10, pageIndex: 1, country: "United Kingdom");
            SearchPeople(pageSize: 10, pageIndex: 1, gender: "Male");
        }

        static People SearchPeople(int pageSize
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
}
```
