Clients may be defined using the `Twirp::Client` DSL, which can be [auto-generated from a .proto file](Code-Generation) (same as service definitions).

```ruby
class HelloWorldClient < Twirp::Client
  package "example"
  service "HelloWorld"
  rpc :Hello, HelloRequest, HelloResponse, :ruby_method => :hello
end
```

## Instantiate a Client

Clients can be instantiated with the service base url. 

```ruby
client = HelloWorldClient.new("http://localhost:3000/twirp")
```

For more advanced HTTP setup, use a Faraday connection.

### Configure HTTP connection with Faraday

Twirp takes care of routing, serialization and error handling. Low-level HTTP behavior can be configured with [Faraday](https://github.com/lostisland/faraday) middleware. For example:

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

## Make RPC calls

RPC calls are methods in the client. For example, the `HelloWorld` client has the method `.hello`:

```ruby
resp = client.hello(name: "World")
if resp.error
  puts resp.error # Twirp::Error
else
  puts resp.data  # HelloResponse (response message class)
end
```

As an alternative, you can use the more general `.rpc` method in the client (e.g. `client.rpc(:Hello, name: "World")`). This is useful if a service RPC collides with a Ruby method like `to_s`.

The response is a [Twirp::ClientResponse](https://github.com/twitchtv/twirp-ruby/blob/master/lib/twirp/client_resp.rb) object with the `data` and `error` properties. If the request succeeds, `resp.data` is an instance of the response message class. If the request fails, `resp.error` is the `Twirp::Error` returned by the service.

### Twirp::Error responses

The [Twirp::Error](https://github.com/twitchtv/twirp-ruby/blob/master/lib/twirp/error.rb) class has a well defined set of codes that can be inspected to decide how to handle the service error:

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

Service 4xx and 5xx errors are returned as `resp.error` values, but exceptions happening on the network level, driver or client are raised as exceptions.

```ruby
begin do
  resp = client.rpc(:Hello, name: "World")
  if resp.error
    puts "Service failed with status 4xx or 5xx"
  end
rescue StandardError => e
  puts "Something crashed on the Client, Faraday connection or HTTP adapter"
end
```

## Protobuf or JSON

Twirp services can serialize RPC messages with either Protobuf or JSON, depending on the `Content-Type` header set by the client. Protobuf is used by default. To force-serialize with JSON, set the `content_type` option as 2nd argument when initializing the client:

```ruby
client = Example::HelloWorldClient.new(conn, content_type: "application/json")
resp = client.hello(name: "World") # request and response serialized as JSON
```


## Using Twirp::ClientJSON as a type-free alternative: 

If you just want to make a few quick requests from the console, you can use a `Twirp::ClientJSON`. This doesn't require the service definition DSL, but in the other hand, request and response values are just key-values in a Hash:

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

This script could be copy-pasted in the console without even knowing about the service `.proto` definition.