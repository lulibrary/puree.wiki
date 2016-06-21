#### event
The associated event.
```ruby
{
  "uuid" => "xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx",
  "title" => "An interesting event title"
}
```

#### file
An array of files.

```ruby
[
  {
    "name" => "foo.csv",
    "mime" => "application/octet-stream",
    "size" => "1616665158",
    "url" => "http://example.com/ws/rest/files/12345678/foo.csv",
  },
]
```

#### organisation
An array of involved organisations, each one in the same format as [Dataset owner](dataset#owner).

#### person
An array of involved persons, each one in the same format as [Dataset person](dataset#person).

#### status
An array of stages with their dates.
```ruby
[
  {
    "stage": "E-pub ahead of print",
    "date": {
      "year": "2016",
      "month": "6",
      "day": "17"
    }
  },
  {
    "stage": "Published",
    "date": {
      "year": "2016",
      "month": "6",
      "day": ""
    }
  }
]
```