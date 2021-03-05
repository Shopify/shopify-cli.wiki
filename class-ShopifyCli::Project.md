ShopifyCli::Project captures the current project that the user is working on.
This class can be used to fetch and save project environment as well as the
project config `.shopify-cli.yml`.

- [Class Methods](#class-methods)
  - [current](#current)
  - [has_current?](#has_current)
  - [current_project_type](#current_project_type)
  - [write](#write)
  - [project_name](#project_name)
  - [clear](#clear)
- [Instance Methods](#instance-methods)
  - [env](#env)
  - [config](#config)
- [Includes](#includes)

## Class Methods

### current
`current(force_reload: false)`
will get an instance of the project that the user is currently operating on.
This is used for access to project resources.

#### Parameters

*   `force_reload` - whether to force a reload of the project files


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
# File lib/shopify-cli/project.rb, line 35
def current(force_reload: false)
  clear if force_reload
  at(Dir.pwd)
end
```
</p></details>

---

### has_current?
`has_current?()`
will return true if the command line is currently within a project

#### Returns

*   `has_current?` - boolean, true if there is a current project


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/project.rb, line 47
def has_current?
  !directory(Dir.pwd).nil?
end
```
</p></details>

---

### current_project_type
`current_project_type()`
will fetch the project type of the current project. This is mostly used for
internal project type loading, you should not normally need this.

#### Returns

*   `type` - a symbol of the name of the project type identifier. i.e. [rails,
    node] This will be nil if the user is not in a current project.


#### Example

    type = ShopifyCli::Project.current_project_type

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/project.rb, line 64
def current_project_type
  return unless has_current?
  current.config[&quot;project_type&quot;].to_sym
end
```
</p></details>

---

### write
`write(ctx, project_type:, organization_id:, **identifiers)`
writes out the `.shopify-cli.yml` file. You should use this when creating a
project type so that the rest of your project type commands will load in this
project, in the future.

#### Parameters

*   `ctx` - the current running context of your command
*   `project_type` - a string or symbol of your project type name
*   `organization_id` - the id of the partner organization that the app is
    owned by. Used for metrics
*   `identifiers` - an optional hash of other app identifiers


#### Example

    type = ShopifyCli::Project.current_project_type

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/project.rb, line 85
def write(ctx, project_type:, organization_id:, **identifiers)
  require &quot;yaml&quot; # takes 20ms, so deferred as late as possible.
  content = Hash[{ project_type: project_type, organization_id: organization_id.to_i }
    .merge(identifiers)
    .collect { |k, v| [k.to_s, v] }]
  content[&quot;shopify_organization&quot;] = true if Shopifolk.acting_as_shopify_organization?

  ctx.write(&quot;.shopify-cli.yml&quot;, YAML.dump(content))
  clear
end
```
</p></details>

---

### project_name
`project_name()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/project.rb, line 96
def project_name
  File.basename(current.directory)
end
```
</p></details>

---

### clear
`clear()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/project.rb, line 100
def clear
  @at = nil
  @dir = nil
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
# File lib/shopify-cli/project.rb, line 144
def env
  @env ||= begin
             Resources::EnvFile.read(directory)
           rescue Errno::ENOENT
             nil
           end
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
# File lib/shopify-cli/project.rb, line 168
def config
  @config ||= begin
    config = load_yaml_file(&quot;.shopify-cli.yml&quot;)
    unless config.is_a?(Hash)
      raise ShopifyCli::Abort, Context.message(&quot;core.yaml.error.not_hash&quot;, &quot;.shopify-cli.yml&quot;)
    end

    # The app_type key was deprecated in favour of project_type, so replace it
    if config.key?(&quot;app_type&quot;)
      config[&quot;project_type&quot;] = config[&quot;app_type&quot;]
      config.delete(&quot;app_type&quot;)
    end

    config
  end
end
```
</p></details>

---

## Includes

- SmartProperties
