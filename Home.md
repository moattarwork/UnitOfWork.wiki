# Introduction
Unit of work package is a simple implementation of generic Unit of Work and Repository pattern for .net core 2.0 and entity framework core.

It provides minimalistic set of methods to fulfill:
* Synchronous and Asynchronous query execution
* Transaction support
* Batch operations

## Reading data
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





##   
