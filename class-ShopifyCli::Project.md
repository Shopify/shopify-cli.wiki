ShopifyCli::Project captures the current project that the user is working on.
This class can be used to fetch and save project environment as well as the
project config `.shopify-cli.yml`.

- [Class Methods](#class-methods)
  - [current](#current)
  - [current_project_type](#current_project_type)
  - [write](#write)
- [Instance Methods](#instance-methods)
  - [env](#env)
  - [config](#config)
- [Includes](#includes)

## Class Methods

### current
`current()`
will get an instance of the project that the user is currently operating on.
This is used for access to project resources.

#### Returns

*   `project` - a Project instance if the user is currently in the project.


#### Raises

*   `ShopifyCli::Abort` - If the cli is not currently in a project directory
    then this will be raised with a message implying that the user is not in a
    project directory.


#### Example

    project = ShopifyCli::Project.current

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/project.rb, line 32
def current
  at(Dir.pwd)
end
```
</p></details>

---

### current_project_type
`current_project_type()`
will fetch the project type of the current project. This is mostly used for
internal project type loading, you should not normally need this.

#### Returns

*   `type` - a string of the name of the app identifier. i.e. [rails, node]
    This will be nil if the user is not in a current project.


#### Example

    type = ShopifyCli::Project.current_app_type

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/project.rb, line 49
def current_project_type
  proj_dir = directory(Dir.pwd)
  return if proj_dir.nil?
  current.config[&#39;app_type&#39;].to_sym
end
```
</p></details>

---

### write
`write(ctx, app_type, identifiers = {})`
writes out the `.shopify-cli.yml` file. You should use this when creating a
project type so that the rest of your project type commands will load in this
project, in the future.

#### Parameters

*   `ctx` - the current running context of your command
*   `app_type` - a string or symbol of your app type name
*   `identifiers` - an optional hash of other app identifiers


#### Example

    type = ShopifyCli::Project.current_app_type

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/project.rb, line 70
def write(ctx, app_type, identifiers = {})
  require &#39;yaml&#39; # takes 20ms, so deferred as late as possible.
  content = {
    &#39;app_type&#39; =&gt; app_type,
  }.merge(identifiers)
  ctx.write(&#39;.shopify-cli.yml&#39;, YAML.dump(content))
end
```
</p></details>

---

## Instance Methods

### env
`env()`
will read, parse and return the envfile for the project

#### Returns

*   `env` - An instance of a ShopifyCli::Resources::EnvFile


#### Example

    ShopifyCli::Project.current.env

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/project.rb, line 117
def env
  @env ||= Resources::EnvFile.read(directory)
end
```
</p></details>

---

### config
`config()`
will read, parse and return the .shopify-cli.yml for the project

#### Returns

*   `config` - A hash of configuration


#### Raises

*   `ShopifyCli::Abort` - If the yml is invalid or poorly formatted
*   `ShopifyCli::Abort` - If the yml file does not exist


#### Example

    ShopifyCli::Project.current.config

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/project.rb, line 137
def config
  @config ||= begin
    config = load_yaml_file(&#39;.shopify-cli.yml&#39;)
    unless config.is_a?(Hash)
      raise ShopifyCli::Abort, Context.message(&#39;core.project.error.cli_yaml.not_hash&#39;)
    end
    config
  end
end
```
</p></details>

---

## Includes

- SmartProperties
