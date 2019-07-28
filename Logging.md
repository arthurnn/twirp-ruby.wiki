Twirp doesn't have built in logging functionality, but it is Rack application and also highly customizable through [service hooks](Service-Hooks). In other words, Twirp doesn't have configuration, but you can plug it your logging  functionality using Rack middleware or request life-cycle hooks.

This is also true for server stats, error reporting and authorization checks.

Here are a few examples to configure logging that could work for you.

### Setup example

A Twirp-Ruby [service handler](Service-Handlers) can be mounted as a Rack app in many different ways. But to have specific examples, we will define a [rakup config.ru](https://github.com/rack/rack/wiki/(tutorial)-rackup-howto) file that could be easily deployed to [Heroku](https://devcenter.heroku.com/articles/rack).

A `config.ru` file with no customization:

```ruby
require './helloworld' # your service definition and handler

handler = HelloWorldHandler.new()
service = HelloWorld::HelloWorldService.new(handler)
run service
```

### Using the logger in the service handler

If the logger is a global variable, you can require and access it from your service handler implementation. If you don't like using globals, you can use dependency injection; define a `@logger` variable in your handler, and initialize it on the constructor:

```ruby
logger = Logger.new('log/app.log')
handler = HelloWorldHandler.new(logger)
```

### Log every request with Rack Middleware

The simplest way to log every request is using [Rack::CommonLogger](https://github.com/rack/rack/blob/master/lib/rack/common_logger.rb) middleware, which prints every request in the [Apache common log format](http://httpd.apache.org/docs/1.3/logs.html#common):

```ruby
require './helloworld' # your service definition and handler

logger = Logger.new('log/app.log')
use Rack::CommonLogger, logger

handler = HelloWorldHandler.new(logger)
service = HelloWorld::HelloWorldService.new(handler)
run service
```

The "caveat" for using Rack middleware is that it works on the HTTP level, which doesn't give you specific information about the Twirp service. Error responses will have the HTTP status (`404`, `400`, `500`, etc.) but not the specific Twirp error code (`not_found`, `invalid_argument`, `internal`, etc.). But this may be fine in your case. Example logged requests will look like this:

```
127.0.0.1 - foo [10/Oct/2000:13:55:36 -0700] "POST /twirp/example.HelloWorld/Hello HTTP/1.0" 200 2326
127.0.0.1 - foo [10/Oct/2000:13:55:37 -0700] "POST /twirp/example.HelloWorld/Other HTTP/1.0" 404 326
```

### Custom logging with Service Hooks

Twirp service hooks give you greater visibility on the different request parameters. The following example logs every request with the time it took to complete.

```ruby
# Setup a Twirp service with hooks to log every request.
def setup_logging_hooks(svc, logger)
  svc.before do |rack_env, env|
    env[:request_start_time] = Time.now
  end

  svc.on_success do |env|
    logger.info(format_log(svc, env, nil))
  end

  svc.on_error do |twerr, env|
    logger.info(format_log(svc, env, twerr))
  end

  svc.exception_raised do |e, env|
    # Log uncaught exception stacktraces. This is in addition to the on_error hook,
    # that already logs the request internal error that results form this exception.
    logger.error("[Exception] #{e}\n#{e.backtrace.join("\n")}")
  end
end

# Format log for a Twirp service request.
def format_log(svc, env, twerr)
  code = twerr ? twerr.to_s : 'OK'
  duration = duration_ms_since(env[:request_start_time])
  return "#{svc.service_name}.#{env[:rpc_method]} [#{duration}ms] #{twerr.to_s}"
end

def duration_ms_since(start)
  return 0 unless start
  ((Time.now - start) * 1000).to_i
end
```

Use the method `setup_logging_hooks` on the servie in the `config.ru` file:

```ruby
require './helloworld' # your service definition and handler

logger = Logger.new('log/app.log')

handler = HelloWorldHandler.new(logger)
service = HelloWorld::HelloWorldService.new(handler)
setup_logging_hooks(service, logger)
run service
```

This approach requires more thinking, but you have full control over what is being logged and its format. The Twirp `env` passed to the hooks has information about the request `env[:rpc_method]` and `env[:input]`, and the response `env[:output]`. If you want you can also log the request and/or response parameters with that, maybe filtering protected parameters like `:password`.

