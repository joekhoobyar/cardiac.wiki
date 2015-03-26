# Modelling examples

```ruby
class Example < Cardiac::Model::Base
  self.base_resource = 'http://localhost/example'

  self.key_attributes = %w(example_id)
  
  attribute :example_id,  type: Integer
  attribute :name,        type: String
end

ex1 = Example.new
ex1.id      # => nil
ex1.to_key  # => nil

ex2 = Example.new(example_id: 123)
ex2.id      # => '123'
ex2.to_key  # => [123]
```