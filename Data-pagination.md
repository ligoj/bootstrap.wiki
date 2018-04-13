# Code summary
```java
@Autowired
private PaginationJson paging;
...
@GET
public TableItem<Project> findAll(@Context final UriInfo uriInfo,
  @QueryParam(DataTableAttributes.SEARCH) final String criteria) {
  final Page<Project> findAll = repository.find(criteria), paging.getPageRequest(uriInfo, ORDERED_COLUMNS));
  return paging.applyPagination(uriInfo, findAll, Function.identity());
}
```
See `PaginationJson.java`

# Description
