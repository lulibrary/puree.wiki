#### organisation
An array of involved organisations, each one in the same format as [owner](#owner).

#### owner
Organisation responsible.

```ruby
{
  "uuid" => "xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx",
  "name" => "Institute for the Arts",
  "type" => "Department"
}
```

#### person
An array of involved persons, each one in the same format as [Dataset person](dataset#person).

#### temporal
```ruby
{
  "temporal" => {
    "expected" => {
      "start" => "2016-03-01Z",
      "end" => "2018-02-28Z"
    },
    "actual" => {
      "start" => "2016-03-01Z",
      "end" => ""
    }
  }
}
```