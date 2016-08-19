Set the endpoint for Pure (e.g. `http://www.example.com/ws/rest`) and the authentication credentials. Basic authentication is off by default and must be turned on explicitly with a parameter.

```ruby

# Global settings using a block
Puree.configure do |config|
  config.base_url   = ENV['PURE_BASE_URL']
  config.username   = ENV['PURE_USERNAME']   # optional, default nil
  config.password   = ENV['PURE_PASSWORD']   # optional, default nil
  config.basic_auth = true                   # optional, default false
end

# Global settings individually
Puree.base_url   = ENV['PURE_BASE_URL']
Puree.username   = ENV['PURE_USERNAME']      # optional, default nil
Puree.password   = ENV['PURE_PASSWORD']      # optional, default nil
Puree.basic_auth = true                      # optional, default false

# Use global settings
d = Puree::Dataset.new

# Override one or more global settings in an instance
d = Puree::Dataset.new base_url:   ENV['ANOTHER_PURE_BASE_URL'],
                       username:   ENV['ANOTHER_PURE_USERNAME'],  # optional, default nil
                       password:   ENV['ANOTHER_PURE_PASSWORD'],  # optional, default nil
                       basic_auth: true                           # optional, default false
```