# Datamodel
eFaps uses a Conceptual Data Model (CDM) or Logical Data Model (LDM) and **not** a Physical Data Model that is reflected in the Database. Furthermore the data model is designed to be easy extendible and therefore for every instance will be different. The definition of the actual model is done using Configuration Items in form of XML-files.
The data model is an Object data model structured hierarchically with "Type" being the highest level and uses inheritance for Attributes etc.


# Hierarchy
The data is structured hierarchically. A "Type" contains a set of "Attributes", "AttributeSets", "Triggers" which are inherited to the children of a "Type".

### Type Hierarchy
* _**Abstract Document**_ has the Attributes _**Nombre**_, _**Date**_, _**Contact**_
* _**Total Document**_ has the Attributes _**Total**_, _**Subtotal**_, _**Tax**_

==> _**Invoice**_ inherits the Attributes _**Nombre**_, _**Date**_, _**Contact**_, _**Total**_, _**Subtotal**_, _**Tax**_


[[https://rawgit.com/eFaps/Utils/master/images/TypeHierachy.svg|alt=Type Hierachy|width=800px]]