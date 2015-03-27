# Caching support

Cardiac has rich support for client-side caching, right out of the box.

## HTTP compliant client-side cache

Cardiac uses `rack-client` along with `rack-cache` middleware.  This means that whatever HTTP cache-control response headers are set by the remote system will be respected by cardiac's HTTP client, with fully conforming HTTP cache control semantics.  A non-safe method like PUT, POST or DELETE will invalidate any cache entries for the same resource.  

## Rails per-request cache

In addition to full HTTP cache control support, Cardiac also supplies a per-request cache for your Rails application.  This means that while your Rails application is serving a request, any Cardiac GET or HEAD request issued by your application for the same URL is performed only once.

## Model-level caching

```ruby
class Example < Cardiac::Model::Base
  self.base_resource = 'http://localhost/example'

  cache_all!

  # ... snip ...
end
```

