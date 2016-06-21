Uses limit and offset like [Collection](collection of resources). Resources available :dataset.

```ruby
p = Puree::Download.new
metadata = p.find resource: :dataset,
                  limit:    1000
```

An array of hashes, where each hash is a resource.

```ruby
[
  {
    "uuid" => "xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx",
    "download" => "1999"
  },
  {
    "uuid" => "xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx",
    "download" => "666"
  },
]
```