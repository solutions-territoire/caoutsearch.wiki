Define a date filter :

```ruby
class ArticleSearch < Caoutsearch::Search::Base
  filter :published_on, as: :date
end
```

Then, you can pass the same parameter to generate a query:

```ruby
Article.search(published_on: Date.today)

# {
#   "query": { 
#     "bool": { 
#       "filter": [ 
#         { "range": { "published_on": { "gte": "2022-23-11", "lte": "2022-23-11"}}}
#       ]
#     }
#   }
# }
```

The date filter accepts various types of input and also support [elasticsearch date math](https://www.elastic.co/guide/en/elasticsearch/reference/current/common-options.html#date-math):
```ruby
Article.search(published_on: Date.today)                  # Date
Article.search(published_on: Time.zone.now)               # Time w/wo timezone
Article.search(published_on: "2022-10-11")                # String with JSON date 
Article.search(published_on: "2022-10-01T08:00:00.000Z")  # String with JSON time 
Article.search(published_on: "now+2w/d")                  # String with Elasticsearch date math
```

You can pass several values in an `Array`:
```ruby
Article.search(published_on: ["2022-10-01", "2022-11-01", "2022-12-01"])
Article.search(published_on: ["2022-10-01", "2022-11-01", "2022-12-01"])
```

You can pass a boolean to search for existing or not-existing document:
```ruby
Article.search(published_on: true)
Article.search(published_on: false)
```

You can pass a `Range` to build a range query.
It accepts  
- closed, beginless or endless
- a 3-dots range to exclude last value
- with any of the types described above (`String`, `Date` or `Time`)

```ruby
Article.search(published_on: "2022-12-25".."2022-12-25")
Article.search(published_on: "now-6M"..."now+6M")
Article.search(published_on: Date.today..)
Article.search(published_on: .."now")
```

You can also pass an `Hash` with explicit operators:
```ruby
Article.search(published_on: {less_than: "2022-12-25"})
Article.search(published_on: {less_than_or_equal: "2022-12-25"})
Article.search(published_on: {greater_than: "2022-12-25"})
Article.search(published_on: {greater_than_or_equal: "2022-12-25"})
Article.search(published_on: {between: ["2022-12-25", "2022-12-25"]})
```

You can also pass an `Array` in an `Array` to define ranges:
```ruby
Article.search(published_on: [["now-6M/d", "now"]])
Article.search(published_on: [[1.month.ago, Date.today]])
```

Finally, it accepts a special `String` with 2 dots to also define a range, with all of the accepted string value (date, time or ES date math)
```ruby
Article.search(published_on: "now-6M/d..now")
Article.search(published_on: "now..")
Article.search(published_on: "..2023-01-01")
```