# Architecture
eFaps uses a variation of the Three-tier architecture. (see [Wikipedia](https://en.wikipedia.org/wiki/Multitier_architecture) for basic explanations).

## Presentation tier
The Standard User interface can be accessed by using one of the current Browsers like [Firefox](https://www.mozilla.org/en-US/firefox/products/), [Chrome](https://www.google.com/chrome/) etc. As an alternative the [eFaps-Console](https://github.com/eFaps/eFapsApp-Console) can be used for administrative Functions. For delivering the Webinterface [Apache Wicket](http://wicket.apache.org/) is used as main component. The console is connected to the middle tier via RESTful Web services by using [Jersey](https://jersey.java.net/).

## Middle tier
The [eFaps-Kernel](https://github.com/eFaps/eFapsApp-Kernel) provides the middle tier. It uses the CI-Items (Configuration Items) to provide logic, type hierarchy, access control, user interface definition etc.

## Cache
To reduce the traffic to the database and speed up the processing and response times [Infinispan] (http://www.infinispan.org) is used as Caching mechanism.

## Data tier
For the data tier various different Databases that work with [SQL] (https://en.wikipedia.org/wiki/SQL) (SQL-92) can be used. Up to date MySQL, Derby, Oracle and PostgreSQL where used in different implementation. The use of [PostgreSQL](http://www.postgresql.org/) is highly recommended due to the reason that it is used mainly during development and provides the most used implementations.

[[https://rawgit.com/eFaps/Utils/master/images/Architecture.svg|alt=Architecture|width=800px]]


# Request Example
This is just a very simple example how a sequence of request might by running through the different levels.

1. A User asks "Get all Invoices and show their document number and total" by interacting with a Browser
2. The kernel retrieves the request and translates it in the language for the database to get the objects
3. The database returns the list of objects
4. Kernel validates the access to the returned objects by request access rights from the database
5. Database returns access rights for objects
6. Kernel caches access rights
7. Kernel requests object information based on the access rights from database
8. Database returns object information
9. Kernel sends information to Userinterface

Due to the use of the Caching mechanism the response time to  a second request containing a similar User question can be reduced strongly.

