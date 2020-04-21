class ShopifyCli::Heroku
========================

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

# Constants
- `DOWNLOAD_URLS` 

# Class Methods

---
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

# Instance Methods

---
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
  @ctx.abort(&quot;Could not authenticate with Heroku&quot;) unless result.success?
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
  @ctx.abort(&#39;Heroku app could not be created&#39;) unless status.success?
  @ctx.puts(output)

  new_remote = output.split(&quot;\n&quot;).last.split(&quot;|&quot;).last.strip
  result = @ctx.system(&#39;git&#39;, &#39;remote&#39;, &#39;add&#39;, &#39;heroku&#39;, new_remote)

  msg = &quot;Heroku app created, but couldn’t be set as a git remote&quot;
  @ctx.abort(msg) unless result.success?
end
```
</p></details>

---
### deploy
`deploy(branch_to_deploy)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 37
def deploy(branch_to_deploy)
  result = @ctx.system(&#39;git&#39;, &#39;push&#39;, &#39;-u&#39;, &#39;heroku&#39;, &quot;#{branch_to_deploy}:master&quot;)
  @ctx.abort(&quot;Could not deploy to Heroku&quot;) unless result.success?
end
```
</p></details>

---
### download
`download()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 42
def download
  return if installed?

  result = @ctx.system(&#39;curl&#39;, &#39;-o&#39;, download_path, DOWNLOAD_URLS[@ctx.os], chdir: ShopifyCli::ROOT)
  @ctx.abort(&quot;Heroku CLI could not be downloaded&quot;) unless result.success?
  @ctx.abort(&quot;Heroku CLI could not be downloaded&quot;) unless File.exist?(download_path)
end
```
</p></details>

---
### install
`install()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 50
def install
  return if installed?

  result = @ctx.system(&#39;tar&#39;, &#39;-xf&#39;, download_path, chdir: ShopifyCli::ROOT)
  @ctx.abort(&quot;Could not install Heroku CLI&quot;) unless result.success?

  @ctx.rm(download_path)
end
```
</p></details>

---
### select_existing_app
`select_existing_app(app_name)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 59
def select_existing_app(app_name)
  result = @ctx.system(heroku_command, &#39;git:remote&#39;, &#39;-a&#39;, app_name)

  msg = &quot;Heroku app `#{app_name}` could not be selected&quot;
  @ctx.abort(msg) unless result.success?
end
```
</p></details>

---
### whoami
`whoami()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/heroku.rb, line 66
def whoami
  output, status = @ctx.capture2e(heroku_command, &#39;whoami&#39;)
  return output.strip if status.success?
  nil
end
```
</p></details>
