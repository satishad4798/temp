
# What is Database Caching?
A cache is a collection of items.

You can think of a cache as a stockpile of something that you need to keep handy for quick access in a time of need. For example, a cache of medicines or a stock of food items.

When it comes to software engineering, the meaning isn’t so different.

Think about a bunch of bestseller products on an e-commerce website, a list of country codes, or the most popular posts on your blog.

What do these things have in common?

Yes, they are all frequently needed by the users.

Going to the database every single time a user asks for these frequently accessed items is a serious drag on performance.

Why not store the frequently accessed data in temporary storage that is faster than database access?

This temporary storage location

![alt text](image.png)

https://newsletter.systemdesigncodex.com/p/database-caching-strategies 


# Database Caching Strategies
If you find database caching useful and want to use it to build your next million-dollar application, it’s important to evaluate the various strategies at your disposal.

Each strategy has a slightly different twist on the relation between the cache and the database.

This twist can have a good deal of impact on how you end up designing your application.

Let’s look at these strategies:

# Different types of caching
## local
Caching can be broadly categorized into two types: local caching and distributed caching.

Local caching refers to storing data on a single machine or within a single application. It’s commonly used in scenarios where data retrieval is limited to one machine or where the volume of data is relatively small. Examples of local caching include browser caches or application-level caches.

## distributed
Distributed caching involves storing data across multiple machines or nodes, often in a network. This type of caching is essential for applications that need to scale across multiple servers or are distributed geographically. Distributed caching ensures that data is available close to where it’s needed, even if the original data source is remote or under heavy load.


# The need for distributed caching
Challenges with local caching in distributed systems
Local caching, while effective for single-machine applications, faces limitations in distributed systems. As applications scale and serve users from various locations, relying solely on local caching can lead to data inconsistencies, increased latency, and potential bottlenecks. For instance, if one server updates its local cache but other servers remain unaware of this change, users might receive outdated data.

# Benefits of distributed caching
Distributed caching addresses the limitations of local caching by storing data across multiple machines or nodes in a network. This approach offers several advantages:

Scalability: As traffic to an application grows, additional cache servers can be added to the distributed cache system without disrupting existing operations.
Fault tolerance: If one cache server fails, requests can be rerouted to another server, ensuring continuous availability of cached data.
Performance: Data is stored closer to the user, reducing the time taken to fetch it and improving response times.
Example of the benefits of distributed caching
Imagine a global online retailer with customers accessing its platform from multiple continents. If the retailer uses local caching, a user in Asia might experience slower response times when accessing data stored in a server in North America. With distributed caching, the retailer can store frequently accessed data in cache servers located in Asia, North America, and other regions. As a result, users receive data from the nearest cache server, ensuring a consistent and fast browsing experience regardless of their location.

# Best practices for cache management
- Effective cache management is crucial for maximizing the benefits of distributed caching. Some best practices include:

- `Cache Eviction`: Implement appropriate cache eviction policies, such as Least Recently Used (LRU) or Time to Live (TTL), to ensure that the cache remains updated and relevant.
`Data Consistency:` Ensure that the cache remains consistent with the primary data source, especially in scenarios where data is frequently updated.
`Monitoring`: Regularly monitor cache hit and miss rates to understand cache effectiveness and make necessary adjustments.
`Scalability`: Design the cache infrastructure to be scalable, allowing for easy addition of new cache nodes as the application grows.

# Different caching strategies


## Read strategies
#
## write strategies
# Caching patterns



1 - Cache-Aside (Lazy Loading)
 - reference : https://www.enjoyalgorithms.com/blog/cache-aside-caching-strategy
 - https://newsletter.techworld-with-milan.com/p/caching-the-single-most-helpful-strategy
 -  https://newsletter.systemdesign.one/p/caching-patterns

- We should use it when cache misses are rare, and DB read is acceptable. The thundering herd problem can cause problems during cache misses in this strategy (read more in the last section).

![alt text](image-1.png)
![alt text](image-2.png)
## Advantages:
 
Simpler implementation. Application logic handles cache updates.

More granular control over what's cached.

The cache only holds actively requested data.

## Disadvantages:

Extra database access on cache miss (potentially 3 round trips).
Data can become stale if the origin isn't updated through the cache.
![alt text](image-3.png)


In this strategy, the application code is responsible for loading data into the cache.

The application first checks the cache for the requested data.          
If the data is found (cache hit), it is returned to the user.
If the data is not found (cache miss), the application fetches it from the database,
stores it in the cache, and then returns it to the user.
This strategy is simple and widely used. It allows the application to control what gets cached and when.
2 - Read-Through
In this strategy, the cache itself is responsible for loading data from the database.
When the application requests data, it first checks the cache.
If the data is found (cache hit), it is returned to the user.
If the data is not found (cache miss),
the cache fetches it from the database, stores it in the cache, and then returns it to the user.
This strategy abstracts the caching logic away from the application, making it easier to manage.
3 - Write-Through
In this strategy, both the cache and the database are responsible for loading data.

When the application writes data, it writes to both the cache and the database simultaneously.
This ensures that the cache is always consistent with the database, but it can introduce some latency since the write operation has to be completed in both places before returning a response to the user.
4 - Write-Behind (Write-Back)
In this strategy, the application writes data to the cache first, and the cache is responsible for
asynchronously writing the data to the database.
This can improve performance since the application can return a response to the user immediately after writing to the cache.
However, it introduces the risk of data loss if the cache crashes before the data is written to the database.

which strategy to choose?
 - each strategy has its pros and cons.
 OF COURSE EVERY STRATEGY COMES WITH PROS AND CONS, SO BASED ON OUR ARCHITECTURE WE HAVE CHOOSE THE MOST FEASIBLE ONE. NO ARCHITECTURE IS PERFECT AND IMPROVING THE DRAWBACKS ON EVERY ITERATION WILL HELP TO BUILD A MORE PERFECT ARCHITECTURE.





# Pre-caching /early caching

What is Pre-caching?
Pre-caching is a technique used to proactively cache data in anticipation of future requests.

The idea is to cache in advance data that has a high probability of being accessed so that you can serve it faster when requested by a user.

See the below diagram that shows the concept of pre-caching.


Why Pre-caching?
Does pre-caching sound like a lot of trouble?

In my experience, its advantages outweigh the difficulties.

Here are a few important benefits:

1 - Performance Improvement
When you pre-cache data, you reduce the load time for your application.

This can be a shot in the arm for an application with a high volume of traffic.

2 - Better User Experience
No one likes websites where accessing a page feels like exorcising a demon.

Faster load time resulting from pre-caching improves the user experience. It also improves the availability of the system.

3 - Cost Savings
Pre-caching helps keep more money in the bank or invest elsewhere.

For example, by pre-caching data on a CDN, you are reducing the load on the origin server. This saves bandwidth and reduces the server costs.

4 - Reliability
Pre-caching can help blunt the impact of Denial of Service (DoS) attacks since the application won’t have to serve pre-cached resources from the origin server.

It’s an indirect benefit, but ultimately pre-caching improves the overall reliability and security of the application.



 STEP 1 - Identify frequently accessed data or resources. These resources are good candidates for pre-caching.

For example, most popular blog posts, bestseller product lists and so on. You can also include images, JS files and stylesheets.

👉 STEP 2 - Decide on the caching system to store the pre-cached data.

You could go for a local cache on the user’s device or even a distributed cache running on multiple servers.

👉 STEP 3 - Pre-populate the cache with the identified resources. You can configure the system to perform this step automatically during the system initialization phase.

Alternatively, you can also populate the cache on an on-demand basis as the data is accessed by the users. Remember, pre-caching is all about being proactive.

👉 STEP 4 - Analyze the access patterns and improve the pre-caching algorithm.

This is important to maintain a good cache performance.
