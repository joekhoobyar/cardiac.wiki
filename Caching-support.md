# Caching support

Cardiac has rich support for client-side caching, right out of the box.

## HTTP compliant client-side cache

Cardiac uses `rack-client` along with `rack-cache` middleware.  This means that whatever HTTP cache-control response headers are set by the remote system will be respected by cardiac's HTTP client, with fully conforming HTTP cache control semantics.  A non-safe method like PUT, POST or DELETE will invalidate any cache entries for the same resource.  

## Rails per-request cache

In addition to full HTTP cache control support, Cardiac also supplies a per-request cache for your Rails application.  This means that while your Rails application is serving a request, any Cardiac GET or HEAD request issued by your application for the same URL is performed only once.

## Model-level caching

Using the `cache_all!` declaration in your model allows you to load all records up front, and then direct all subsequent requests for individual records to a class-level cache.  This class-level cache will obey an expiration time set by the remote system's HTTP response headers.

```ruby
class Example < Cardiac::Model::Base
  self.base_resource = 'http://localhost/example'

  cache_all!

  # ... snip ...
end
```

