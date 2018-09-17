Twirp already takes care of HTTP routing and serialization, you don't really need to test that part. To allow your tests to focus on the handler (your code), twirp services have the method `.call_rpc(rpc_method, attrs={}, env={}, req_opts={})`, that calls your handler with the same arguments.

```ruby
require 'minitest/autorun'

class HelloWorldHandlerTest < Minitest::Test

  def test_hello_responds_with_name
    resp = service.call_rpc :Hello, name: "World"
    assert_equal "Hello World", resp.message
  end

  def test_hello_name_is_mandatory
    twerr = service.call_rpc :Hello, name: ""
    assert_equal :invalid_argument, twerr.code
  end

  def service
    handler = HelloWorldHandler.new()
    Example::HelloWorldService.new(handler)
  end
end
```