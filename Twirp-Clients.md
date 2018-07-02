Clients may be defined using the `Twirp::Client` DSL, which can be [auto-generated from a .proto file](Code-Generation) (same as service definitions).

```ruby
class HelloWorldClient < Twirp::Client
  package "example"
  service "HelloWorld"
  rpc :Hello, HelloRequest, HelloResponse, :ruby_method => :hello
end
```

Clients are instantiated with a Faraday connection or the service base url. RPC calls are methods in the client:

```ruby
client = HelloWorldClient.new("http://localhost:3000/twirp")
resp = client.hello(name: "World")
```

As an alternative, you can use the more general `.rpc` method (e.g. `client.rpc(:Hello, name: "World")`) This is useful if a service RPC collides with a Ruby method like `to_s`.

The response is a `Twirp::ClientResponse` object with the `data` and `error` properties. If the request succeeds `resp.data` is an instance of the response message class. If the request fails `resp.error` is the `Twirp::Error` returned by the service.

```ruby
if resp.error
  puts resp.error # Twirp::Error
else
  puts resp.data  # HelloResponse (response message class)
end
```

The [Twirp::Error](https://github.com/twitchtv/twirp-ruby/blob/master/lib/twirp/error.rb) returned by the service can be inspected to decide how to handle the service error:

```ruby
if resp.error
  case resp.error.code
  when :not_found
    puts "Not found: #{resp.error.msg}"
  when :permission_denied
    puts "Thou Shall No Pass!"
  else
    puts resp.error
  end
end
```

The remote service 4xx and 5xx errors are returned as `resp.error` values, but exceptions happening on the network level, driver or client are raised as exceptions.

```ruby
begin do
  resp = client.rpc(:Hello, name: "World")
  if resp.error
    puts "Service failed with status 4xx or 5xx"
  end
rescue StandardError => e
  puts "Something crashed on the client, Faraday connection or http adapter"
end
```

## Configure Clients with Faraday

While Twirp takes care of routing, serialization and error handling, other low-level HTTP options can be configured with [Faraday](https://github.com/lostisland/faraday) middleware. Clients can be initialized with a Faraday connection:

```ruby
conn = Faraday.new(:url => 'http://localhost:3000/twirp') do |c|
  c.use Faraday::Request::Retry
  c.use Faraday::Request::BasicAuthentication, 'login', 'pass'
  c.use Faraday::Response::Logger # log to STDOUT
  c.use Faraday::Adapter::NetHttp # can use different HTTP libraries
end

client = HelloWorldClient.new(conn)
```

Faraday middleware is very powerful and can substantially modify HTTP requests and responses. Make sure not to use middleware that would conflict with the way Twirp clients encode and serialize requests. For example, do not use `Faraday::Request::UrlEncoded`, `Faraday::Request::Multipart`, `FaradayMiddleware::ParseJson`, `Faraday::Response::RaiseError`, etc.

## Protobuf or JSON

Protobuf is used by default. To serialize with JSON, set the `content_type` option as 2nd argument:

```ruby
client = Example::HelloWorldClient.new(conn, content_type: "application/json")
resp = client.hello(name: "World") # request and response serialized as JSON
```

## Type-free Alternative: Add-Hoc ClientJSON

If you just want to make a few quick requests from the console, you can use a `Twirp::ClientJSON`. This doesn't require to use the service definition DSL, but in the other hand, request and response values are non-validated attributes in a Hash:

```ruby
require 'twirp'

host = 'http://localhost:3000/twirp'
client = Twirp::ClientJSON.new(host, package: "example", service: "HelloWorld")

resp = client.rpc(:Hello, name: "World") # serialized with JSON
if resp.error
  puts resp.error # Twirp::Error
else
  puts resp.data # Hash with plain attributes form the JSON response
end
```

This script could be copy-pasted in the console without even knowing about the service .proto definition.