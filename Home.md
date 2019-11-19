# Introduction
Unit of work package is a simple implementation of generic Unit of Work and Repository pattern for .net core 2.0 and entity framework core.
Unit of Work operation, usually identify by a series of operations on data store which maintained in a single transaction and are getting applied to the data store as whole or nothing. Here is a sample of the usage for unit of work package:

```csharp

        var uow = new UnitOfWork<QuickStartDbContext>(context);
        var repository = uow.GetRepository<User>();

        // Make some changes in the repository ...

        await uow.SaveChangesAsync();

``` 

**Repository** is the basic block of Unit of Work which provides minimalistic set of methods to fulfill:
* Synchronous and Asynchronous query execution
* Transaction support
* Batch operations

### Reading data
The library provide a couple of methods to execute a read query for the data, They have been provided in sync and async way so they can be used in the respective situation.

* GetList
* GetListAsync
* GetFirstOrDefault
* GetFirstOrDefaultAsync

The above methods, usually filter the data by first expression but as second parameter, they provide a IQueryable func to enable the developers to add extra aspects of filtering, ordering or restricting the number of records. Here is an example:

```csharp

public async Task<IEnumerable<Post>> LoadPostsAndRelevantTagsForGivenUser(int userId) =>
        await _unitOfWork.GetRepository<Post>()
            .GetListAsync(p => p.UserId == userId, q => q.OrderBy(m => m.PublishDate).Include(m => m.Tags));

```

Also a set of Find and FindAsync have been provided to resolve an entity with the key.

#### Extensions
To facilitate the paging and projection, The following extensions have been provided for IQueryable:

```csharp

IQueryable<T> PagedBy<T>(this IQueryable<T> queryable, PagingOptions options);
IQueryable<T> PagedBy<T>(this IQueryable<T> queryable, int pageIndex, int pageSize);

IQueryable<TResult> ProjectTo<T, TResult>(this IQueryable<T> queryable, Func<T, TResult> projection);

```

### Modifying the data
The following set of methods have been provided to support CRUD operation on entities
* **Insert/InsertAsync**: For adding one or many entity to the data store
* **Update**: To alter the state and structure of an entity in the data store
* **Delete**: To delete an entity with the key or instance



