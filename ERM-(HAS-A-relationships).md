#Binary Relationship & Ternary Relationship

Ternary relationship, for example, Client, Architect, Project all related with Assignment.

Binary relationship, for example, employee and skill relate with qualify

# Cardinality (Crow's Foot)
* Maximum Cardinality: 1:1, 1:N, N:M
* Minimum Cardinality: generally stated as either zero or one. 
 * If Zero [0], then Optional. and no entity instance must participate in the relationship.
 * If One [1], then Mandatory, at least one entity
* Dash line and continue line

# ID-Dependent Entities : 
a weak entity whose identifier includes the identifier of another entity. 
An entity can be ID-dependent to two entities
E.g. 
* Apartment is ID-Dependent on Buildings
* Exam is ID-Dependent on Patient

### The Archetype / Instance Pattern: ||----0 E
Usually it is ||----0 E relationship. But they can be either ID-dependent or non ID-dependent
### The Line / Item Pattern
### Mixed Patterns
### For-Use-BY Pattern





# Weak Entities
Weak Entitity is an entity whose existence depends on the others.
e.g.
* Auto_Model || ---------- 0E Vehicle(Manufacturer, Model, ManufacturingSeqNumber). Vehicle is weak
* Auto_Model || ---------- 0E Vehicle(VIN). Vehicle is independent with Auto_Model. Vehicle is weak but not ID-dependent entity

# Subtype Entities (IS-A relationships)
* THe supertype may have a discriminator
####Exclusive vs. Inclusive (Supertype has a Discriminator attribute)
If subtypes are exclusive, one supertype relates to at most one subtype. E.g. isGradStudent is exclusive.
If 