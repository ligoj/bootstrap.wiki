In addition to the simple integration of libraries/tools, some extensions and features have been added to provide a production ready starter kit.

### [[Data pivot (CSV)]]
Use CSV to import or export data for your tests. More efficient than Java coding, and easier to maintain than SQL queries.
### [[Security]]
Static Spring Security configuration and dynamical RBAC
### [[Configuration]]
Configuration from properties, YAML and database
### [[Data pagination]]
Pagination above Spring-Data with dynamical JPA specification mapping.
### [[Data filtering]]
Dynamical JPA query builder from JSON query
### [[Data validation]]
Jackson, CXF and JPA validation handling
### [[Exception handling]]
Exception mapping to the right HTTP code avoiding the `throws`, `throw new`
### [[Extensions]]
Extensions are important additional features to the native ones. Basically, they add *must have* requested features bu not yet available by the original libraries.
#### [[CXF Ext]]
Auto registration of resources, exception mapping, named parameter support (Java8+) and validation
#### [[Jackson Ext]]
Trimmed payload, enumeration format in/out, type binding error and date in/out
#### [[Spring-Data Ext]]
More built-in functions
#### [[Hibernate Ext]]
Enhanced dialect, modular `orm.xml` and consistant physical model generation.
#### [[Hazelcast Ext]]
Modular `CacheConfig`