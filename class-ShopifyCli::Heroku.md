
- [Constants](#constants)
- [Class Methods](#class-methods)
  - [new](#new)
- [Instance Methods](#instance-methods)
  - [app](#app)
  - [authenticate](#authenticate)
  - [create_new_app](#create_new_app)
  - [deploy](#deploy)
  - [download](#download)
  - [install](#install)
  - [select_existing_app](#select_existing_app)
  - [whoami](#whoami)

## Constants
- `DOWNLOAD_URLS` 

## Class Methods

### new
`new(ctx)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 9
def initialize(ctx)
  @ctx = ctx
end
```
</p></details>

---

## Instance Methods

### app
`app()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 13
def app
  return nil unless (app = git_remote)
  app = app.split(&#39;/&#39;).last
  app = app.split(&#39;.&#39;).first
  app
end
```
</p></details>

---

### authenticate
`authenticate()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 20
def authenticate
  result = @ctx.system(heroku_command, &#39;login&#39;)
  @ctx.abort(@ctx.message(&#39;core.heroku.error.authentication&#39;)) unless result.success?
end
```
</p></details>

---

### create_new_app
`create_new_app()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 25
def create_new_app
  output, status = @ctx.capture2e(heroku_command, &#39;create&#39;)
  @ctx.abort(@ctx.message(&#39;core.heroku.error.creation&#39;)) unless status.success?
  @ctx.puts(output)
end
```
</p></details>

---

### deploy
`deploy(branch_to_deploy)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 31
def deploy(branch_to_deploy)
  result = @ctx.system(&#39;git&#39;, &#39;push&#39;, &#39;-u&#39;, &#39;heroku&#39;, &quot;#{branch_to_deploy}:master&quot;)
  @ctx.abort(@ctx.message(&#39;core.heroku.error.deploy&#39;)) unless result.success?
end
```
</p></details>

---

### download
`download()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 36
def download
  return if installed?

  result = @ctx.system(&#39;curl&#39;, &#39;-o&#39;, download_path, DOWNLOAD_URLS[@ctx.os], chdir: ShopifyCli.cache_dir)
  @ctx.abort(@ctx.message(&#39;core.heroku.error.download&#39;)) unless result.success?
  @ctx.abort(@ctx.message(&#39;core.heroku.error.download&#39;)) unless File.exist?(download_path)
end
```
</p></details>

---

### install
`install()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 44
def install
  return if installed?

  result = if @ctx.windows?
    @ctx.system(&quot;\&quot;#{download_path}\&quot;&quot;)
  else
    @ctx.system(&#39;tar&#39;, &#39;-xf&#39;, download_path, chdir: ShopifyCli.cache_dir)
  end
  @ctx.abort(@ctx.message(&#39;core.heroku.error.install&#39;)) unless result.success?

  @ctx.rm(download_path)
end
```
</p></details>

---

### select_existing_app
`select_existing_app(app_name)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 57
def select_existing_app(app_name)
  result = @ctx.system(heroku_command, &#39;git:remote&#39;, &#39;-a&#39;, app_name)

  msg = @ctx.message(&#39;core.heroku.error.could_not_select_app&#39;, app_name)
  @ctx.abort(msg) unless result.success?
end
```
</p></details>

---

### whoami
`whoami()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 64
def whoami
  output, status = @ctx.capture2e(heroku_command, &#39;whoami&#39;)
  return output.strip if status.success?
  nil
end
```
</p></details>

---
