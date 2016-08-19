Get an array of metadata of resource type specified in constructor. The limit parameter has no maximum value.

```ruby
c = Puree::Collection.new resource: :dataset

# Get metadata for fifty datasets, starting at record ten, created and modified in January 2016
metadata =  c.find limit:          50,            # optional, default 20, no maximum
                   offset:         10,            # optional, default 0
                   created_start:  '2016-01-01',  # optional
                   created_end:    '2016-01-31',  # optional
                   modified_start: '2016-01-01',  # optional
                   modified_end:   '2016-01-31'   # optional

```

Get an array of instances rather than an array of hashes.
```ruby
instance: true
```

Get just the UUIDs.
```ruby
full: false
```