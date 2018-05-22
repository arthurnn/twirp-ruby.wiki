Just like service definitions, clients are defined with the DSL, or [auto-generated from a .proto file](Code-Generation).

```ruby
class HelloWorldClient < Twirp::Client
  package "example"
  service "HelloWorld"
  rpc :Hello, HelloRequest, HelloResponse, :ruby_method => :hello
end
```

Clients are instantiated with the service base url:

```ruby
client = HelloWorldClient.new("http://localhost:3000/twirp")
```

Clients implement the service RPC calls as methods on the client:

```ruby
resp = client.hello(name: "World")
```

As an alternative, in case that a service method collides with a Ruby method, you can always use the more general `.rpc` method:

```ruby
resp = client.rpc(:Hello, name: "World") # alternative
```

If the request fails, the response has an `error` with a `Twirp::Error`. If the request succeeds, the response has `data` with an instance of the response message class.

```ruby
if resp.error
  puts resp.error # <Twirp::Error code:... msg:"..." meta:{...}>
else
  puts resp.data  # <Example::HelloResponse: message:"Hello World">
end
```

#### Configure Clients with Faraday

While Twirp takes care of routing, serialization and error handling, other low-level HTTP options can be configured with [Faraday](https://github.com/lostisland/faraday) middleware. Clients can be initialized with a Faraday connection:

```ruby
conn = Faraday.new(:url => 'http://localhost:3000/twirp') do |c|
  c.use Faraday::Request::Retry
  c.use Faraday::Request::BasicAuthentication, 'login', 'pass'
  c.use Faraday::Response::Logger # log to STDOUT
  c.use Faraday::Adapter::NetHttp # can use different HTTP libraries
end

client = Example::HelloWorldClient.new(conn)
```

#### Protobuf or JSON

Protobuf is used by default. To serialize with JSON, set the `content_type` option as 2nd argument:

```ruby
client = Example::HelloWorldClient.new(conn, content_type: "application/json")
resp = client.hello(name: "World") # request and response serialized as JSON
```

#### Add-hoc JSON requests

If you just want to make a few quick requests from the console, you can make a `Twirp::ClientJSON` instance. This doesn't require a service definition at all, but in the other hand, request and response values are not validated. Responses are just a Hash with attributes.

```ruby
client = Twirp::ClientJSON.new(conn, package: "example", service: "HelloWorld")
resp = client.rpc(:Hello, name: "World") # serialized with JSON, resp.data is a plain Hash
```
