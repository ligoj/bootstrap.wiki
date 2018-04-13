# Code summary
```java
@Autowired
private PaginationJson paginationJson;
...
@GET
public TableItem<Project> findAll(@Context final UriInfo uriInfo,
  @QueryParam(DataTableAttributes.SEARCH) final String criteria) {
  final Page<Object[]> findAll = repository.findLikeName(criteria), paginationJson.getPageRequest(uriInfo, ORDERED_COLUMNS));
  return paginationJson.applyPagination(uriInfo, findAll, Function.identity());
}
```
See `PaginationJson.java`

# Description
