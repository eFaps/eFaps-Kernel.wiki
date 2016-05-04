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

