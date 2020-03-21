# Community Mining

## Description
Given a raw dataset D which represents a Twitter user community (composed of a user list, following-follower relationships, user timeline or general streams), execute an enrichment pipeline P(D) of the dataset. It's possible to compute statistics S on the resulting dataset and query it with composed queries Q to get user views (or tweets?) that meet the criteria of query Q.


## Examples of raw input datasets D (Community C)

* Followers of @nike
* Mentioner of @nike in a time window
* Users into sport


## Examples of enrichment processes P(D)

Contents
* Foursquare checkins
* Presence of concepts (e.g. a brand) in the tweets
* Presence of concepts in the text of linked web pages

Users
* Gender (M/F) of the tweets' authors
* Kind of user: Person/Other


## Example of statistics S on community C

* Most followed users
* Most used hashtags
* Most cited concepts (Brands)
* Geographical distribution of tweets
* Tweets with most retweets


## Examples of query Q on the whole enriched dataset

* The full list of community users that mentioned another footwear brand (Adidas, Reebok, Asics) in the last month and which follow at least one among accounts @x @y @z. 
* The list of the first 100 users (based on a centrality concept) that checked into a Nike store and dwell in Rome.
* The list of the top 10 users per following in my community, which follow at least another footwear brand (Adidas, Reebok, Asics) and checked in or tweeted from Italy.
* The list of users who mentioned several accounts [@x, @y] and wrote at least N tweets from a specific area in Rome.
* The top 10 users (filtering out M, F or "person" type of accounts) which are followed by the followers of @x.


## Example of parameters for query Q

tweet / checkin location (bounding box, ..)
collection of accounts (musicians, brand competitor)
collection of concepts (brand group, musical genre)
account profile features (gender, geo-location, interests, consumer habits, ..)


## References

Lambda Architecture ([Big Data - Nathan Marz and James Warren](http://www.manning.com/marz/))

### “Only Append” Storage (Batch Layer)
Used to store “facts” and successive enrichments and metadata about facts. 
e.g. following, followers, tweets, expanded urls, user gender, concepts found in tweets, 
JSON stored in HDFS (see also Hive, HBase)

### Batch Computation
MapReduce jobs running on “facts”: used to populate Indexed Views
APIs: MapReduce, Pig, Cascading, Scalding, HiveQL, Crunch etc... 

### Indexed Views (Serving Layer)
Used to store results of batch computation, efficient for random reads
Document Store: ElasticSearch, MongoDB, HBase, etc... 
Graph Database: Neo4j, Titan, etc... 

### DSL
A DSL to let a domain expert query the Graph Database and/or the Indexed Views