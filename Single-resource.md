```ruby
d = Puree::Dataset.new

# Get metadata using ID
metadata = d.find id: 12345678

# Reuse instance with another ID
metadata = d.find id: 87654321

# Get metadata using UUID
metadata = d.find uuid: 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'

# Get specific metadata from a hash
metadata['doi']

# Get specific metadata using a method
d.doi

# Access HTTP response
d.response
d.response.body
d.response.code
d.response.headers
```