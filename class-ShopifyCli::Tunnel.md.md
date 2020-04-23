Wraps around ngrok functionality to allow you to spawn a ngrok proccess in the
background and stop the process when you need to. It also allows control over
the ngrok process between application runs.

- [Constants](#constants)
- [Instance Methods](#instance-methods)
  - [stop](#stop)
  - [start](#start)
  - [auth](#auth)
- [Extends](#extends)

## Constants
- `PORT` 
- `DOWNLOAD_URLS` 

## Instance Methods

### stop
`stop(ctx)`
will find and stop a running tunnel process. It will also output if the
operation was successful or not

#### Paramters

*   `ctx` - running context from your command


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/tunnel.rb, line 34
def stop(ctx)
  if ShopifyCli::ProcessSupervision.running?(:ngrok)
    if ShopifyCli::ProcessSupervision.stop(:ngrok)
      ctx.puts(&#39;{{green:x}} ngrok tunnel stopped&#39;)
    else
      ctx.abort(&#39;ngrok tunnel could not be stopped. Try running {{command:killall -9 ngrok}}&#39;)
    end
  else
    ctx.puts(&quot;{{green:x}} ngrok tunnel not running&quot;)
  end
end
```
</p></details>

---

### start
`start(ctx)`
start will start a running ngrok process running in the background. It will
also output the success of this operation

#### Paramters

*   `ctx` - running context from your command


#### Returns

*   `url` - the url that the tunnel is now bound to and available to the
    public


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/tunnel.rb, line 58
def start(ctx)
  install(ctx)
  process = ShopifyCli::ProcessSupervision.start(:ngrok, ngrok_command)
  log = fetch_url(ctx, process.log_path)
  if log.account
    ctx.puts(&quot;{{v}} ngrok tunnel running at {{underline:#{log.url}}}, with account #{log.account}&quot;)
  else
    ctx.puts(&quot;{{v}} ngrok tunnel running at {{underline:#{log.url}}}&quot;)
  end
  ctx.app_metadata = { host: log.url }
  log.url
end
```
</p></details>

---

### auth
`auth(ctx, token)`
will add the users authentication token to our version of ngrok to unlock the
extended ngrok features

#### Paramters

*   `ctx` - running context from your command
*   `token` - authentication token provided by ngrok for extended features


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/tunnel.rb, line 80
def auth(ctx, token)
  install(ctx)
  ctx.system(File.join(ShopifyCli::ROOT, &#39;ngrok&#39;), &#39;authtoken&#39;, token)
end
```
</p></details>

---

## Extends

- SingleForwardable
