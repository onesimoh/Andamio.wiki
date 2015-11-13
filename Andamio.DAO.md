## Andamio.DAO

Andamio.DAO is a data framework that strives to be agnostic but for for the time being only supports Entity Framework; however, additional development efforts may be incurred to support other ORMs such as NHibernate.

Andamio.DAO is based on the Data Access Objects (DAO) pattern and it provides an abstraction over data manipulation to handle all SCRUDL operations in a Fluent approach in a manner that subscribes to the Single Responsibility Principle, which helps eliminate some of the guessing that may take place when deciding where to implement certain functionality by defining clear Separation of Concerns (SoC). 

Each Table or View in the database is mapped to a Data Entity in the Domain Model that describes the attributes and relationships defined in the Data Model. The Data Entity is exclusively managed by the DAO where each DAO is responsible for one and only one Entity in the Domain Model which in turn is mapped to one and only one Table or View in the Data Model. 

Entities and the Domain Model, the Entities defined in the Domain Model should provide a direct mapping to each defined Table and View in the Data Model. The fields Entities should map to each Table Column for the table in the database, entities should also provide access to the various complex relationships that may exist between the Entities, for example for 1..1, 1..*, *..* .

Andamio.DAO is designed to support all types of data cardinality, relationships can be established as one-to-one, one-to-many, or many-to-many. In addition, the state of a particular relationship may be interrogated to determine if it might be stale and needs reloading or if it needs to be retrieved from storage.