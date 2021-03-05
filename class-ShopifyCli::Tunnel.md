Wraps around ngrok functionality to allow you to spawn a ngrok proccess in the
background and stop the process when you need to. It also allows control over
the ngrok process between application runs.

- [Constants](#constants)
- [Instance Methods](#instance-methods)
  - [stop](#stop)
  - [start](#start)
  - [auth](#auth)
  - [stats](#stats)
  - [urls](#urls)
- [Extends](#extends)

## Constants
- `PORT` 
- `DOWNLOAD_URLS` 
- `NGROK_TUNNELS_URI` 
- `TUNNELS_FIELD` 
- `PUBLIC_URL_FIELD` 

## Instance Methods

### stop
`stop(ctx)`
will find and stop a running tunnel process. It will also output if the
operation was successful or not

#### Paramters

*   `ctx` - running context from your command


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/tunnel.rb, line 39
def stop(ctx)
  if ShopifyCli::ProcessSupervision.running?(:ngrok)
    if ShopifyCli::ProcessSupervision.stop(:ngrok)
      ctx.puts(ctx.message(&quot;core.tunnel.stopped&quot;))
    else
      ctx.abort(ctx.message(&quot;core.tunnel.error.stop&quot;))
    end
  else
    ctx.puts(ctx.message(&quot;core.tunnel.not_running&quot;))
  end
end
```
</p></details>

---

### start
`start(ctx, port: PORT)`
start will start a running ngrok process running in the background. It will
also output the success of this operation

#### Paramters

*   `ctx` - running context from your command
*   `port` - port to use to open the ngrok tunnel


#### Returns

*   `url` - the url that the tunnel is now bound to and available to the
    public


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/tunnel.rb, line 64
def start(ctx, port: PORT)
  install(ctx)
  url, account, seconds_remaining = start_ngrok(ctx, port)
  if account
    ctx.puts(ctx.message(&quot;core.tunnel.start_with_account&quot;, url, account))
  else
    if seconds_remaining &lt;= 0
      ctx.puts(ctx.message(&quot;core.tunnel.timed_out&quot;))
      url, _account, seconds_remaining = restart_ngrok(ctx, port)
    end
    ctx.puts(ctx.message(&quot;core.tunnel.start&quot;, url))
    ctx.puts(ctx.message(&quot;core.tunnel.will_timeout&quot;, seconds_to_hm(seconds_remaining)))
    ctx.puts(ctx.message(&quot;core.tunnel.signup_suggestion&quot;, ShopifyCli::TOOL_NAME))
  end
  url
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
# File lib/shopify-cli/tunnel.rb, line 90
def auth(ctx, token)
  install(ctx)
  ctx.system(File.join(ShopifyCli.cache_dir, &quot;ngrok&quot;), &quot;authtoken&quot;, token)
end
```
</p></details>

---

### stats
`stats()`
will return the statistics of the current running tunnels

#### Returns

*   `stats` - the hash of running statistics returning from the ngrok api


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/tunnel.rb, line 102
def stats
  response = Net::HTTP.get_response(NGROK_TUNNELS_URI)
  JSON.parse(response.body)
rescue
  {}
end
```
</p></details>

---

### urls
`urls()`
will return the urls of the current running tunnels

#### Returns

*   `stats` - the array of urls


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/tunnel.rb, line 116
def urls
  tunnels = stats.dig(TUNNELS_FIELD)
  tunnels.map { |tunnel| tunnel.dig(PUBLIC_URL_FIELD) }
rescue
  []
end
```
</p></details>

---

## Extends

- SingleForwardable
