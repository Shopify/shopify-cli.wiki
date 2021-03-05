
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
  app = app.split(&quot;/&quot;).last
  app = app.split(&quot;.&quot;).first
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
  result = @ctx.system(heroku_command, &quot;login&quot;)
  @ctx.abort(@ctx.message(&quot;core.heroku.error.authentication&quot;)) unless result.success?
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
  output, status = @ctx.capture2e(heroku_command, &quot;create&quot;)
  @ctx.abort(@ctx.message(&quot;core.heroku.error.creation&quot;)) unless status.success?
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
  result = @ctx.system(&quot;git&quot;, &quot;push&quot;, &quot;-u&quot;, &quot;heroku&quot;, &quot;#{branch_to_deploy}:master&quot;)
  @ctx.abort(@ctx.message(&quot;core.heroku.error.deploy&quot;)) unless result.success?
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

  result = @ctx.system(&quot;curl&quot;, &quot;-o&quot;, download_path, DOWNLOAD_URLS[@ctx.os], chdir: ShopifyCli.cache_dir)
  @ctx.abort(@ctx.message(&quot;core.heroku.error.download&quot;)) unless result.success?
  @ctx.abort(@ctx.message(&quot;core.heroku.error.download&quot;)) unless File.exist?(download_path)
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
    @ctx.system(&quot;tar&quot;, &quot;-xf&quot;, download_path, chdir: ShopifyCli.cache_dir)
  end
  @ctx.abort(@ctx.message(&quot;core.heroku.error.install&quot;)) unless result.success?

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
  result = @ctx.system(heroku_command, &quot;git:remote&quot;, &quot;-a&quot;, app_name)

  msg = @ctx.message(&quot;core.heroku.error.could_not_select_app&quot;, app_name)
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
  output, status = @ctx.capture2e(heroku_command, &quot;whoami&quot;)
  return output.strip if status.success?
  nil
end
```
</p></details>

---
