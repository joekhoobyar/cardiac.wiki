# Modelling examples

## Declaring a resource

Let's declare a basic example model, using a hard-coded URL.

```ruby
class Example < Cardiac::Model::Base
  self.base_resource = 'http://localhost:8081/example?api_version=1'

  attribute :id,    type: Integer
  attribute :name,  type: String
end
```

Now, let's try that again using the DSL syntax.

```ruby
class Example < Cardiac::Model::Base
  resource 'http://localhost/' do
    path  'example'
    port  8081
    query api_version: 1
  end

  attribute :id,    type: Integer
  attribute :name,  type: String
end
```