Andamio.DAO is a data framework that strives to be agnostic but for for the time being only supports Entity Framework; however, additional development efforts may be incurred to support other ORMs such as NHibernate.

Andamio.DAO is based on the [Data Access Objects (DAO)](http://en.wikipedia.org/wiki/Data_access_object) pattern and it provides an abstraction over data manipulation to handle all SCRUDL operations in a Fluent approach in a manner that subscribes to the [Single Responsibility Principle](http://en.wikipedia.org/wiki/Single_responsibility_principle), which helps eliminate some of the guessing that may take place when deciding where to implement certain functionality by defining clear [Separation of Concerns (SoC)](http://en.wikipedia.org/wiki/Single_responsibility_principle). 

Each Table or View in the database is mapped to a Data Entity in the Domain Model that describes the attributes and relationships defined in the Data Model. The Data Entity is exclusively managed by the DAO where each DAO is responsible for one and only one Entity in the Domain Model which in turn is mapped to one and only one Table or View in the Data Model. 

[Entities and the Domain Model](http://en.wikipedia.org/wiki/Single_responsibility_principle), the Entities defined in the Domain Model should provide a direct mapping to each defined Table and View in the Data Model. The fields Entities should map to each Table Column for the table in the database, entities should also provide access to the various complex relationships that may exist between the Entities, for example for 1..1, 1..*, *..* .

Andamio.DAO is designed to support all types of data cardinality, relationships can be established as one-to-one, one-to-many, or many-to-many. In addition, the state of a particular relationship may be interrogated to determine if it might be stale and needs reloading or if it needs to be retrieved from storage.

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
DAO.For<Person>().Single(match => match.Snn == “111-22-3333”);
```
**Retrieving an entity for a given Key**
```c#
DAO.For<Person>().WithKey(Guid.Parse(...));
```
**Deleting an entity**
```c#
DAO.For<Person>().Delete(person)
```

## Query construction and searches

Andamio.DAO allows you to build a data query from specified criteria. This functionality can be leveraged to provide advanced search capabilities in your code. Query construction will also allow for pagination and provide all the calculations for you regarding total number of pages and total results.

```c#
var query = DAO.For<Person>().Query().Where(match => match.Gender == "Male")
    .WhereIf(height.HasValue, match.Height >= height)
    .WhereIf(age.HasValue, match.Age >= age);

SearchPageSettings pageSettings = new SearchPageSettings(pageSize: 50);
var searchResults = DAO.For<Person>().Search(query, sort: person => person.FullName, pageSettings);

Console.WriteLine("TotalCount: {0}", pageSettings.TotalCount);
Console.WriteLine("IndexStart: {0}", pageSettings.IndexStart);
Console.WriteLine("IndexEnd: {0}", pageSettings.IndexEnd);
Console.WriteLine("PageCount: {0}", pageSettings.PageCount);
Console.WriteLine("Skip: {0}", pageSettings.Skip);

searchResults.ForEach(person => Console.WriteLine(person));
```