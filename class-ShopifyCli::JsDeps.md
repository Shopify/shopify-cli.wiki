ShopifyCli::JsDeps ensures that all JavaScript dependencies are installed for
projects.

- [Class Methods](#class-methods)
  - [install](#install)
- [Instance Methods](#instance-methods)
  - [install](#install)
- [Includes](#includes)

## Class Methods

### install
`install(ctx, verbose = false)`
Proxy to instance method ShopifyCli::JsDeps.new.install.

#### Parameters
*   `ctx`: running context from your command
*   `verbose`: whether to run the installation tools in silent mode


#### Example

    ShopifyCli::JsDeps.install(ctx)

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/js_deps.rb, line 24
def self.install(ctx, verbose = false)
  new(ctx: ctx).install(verbose)
end
```
</p></details>

---

## Instance Methods

### install
`install(verbose = false)`
Installs all of a project's JavaScript dependencies using Yarn or NPM, based
on the project's settings.

#### Parameters
*   `verbose`: whether to run the installation tools in silent mode


#### Example

    # context is the running context for the command
    ShopifyCli::JsDeps.new(context).install(true)

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/js_deps.rb, line 39
def install(verbose = false)
  title = ctx.message(&quot;core.js_deps.installing&quot;, @system.package_manager)
  success = ctx.message(&quot;core.js_deps.installed&quot;)
  failure = ctx.message(&quot;core.js_deps.error.install_error&quot;, @system.package_manager)

  CLI::UI::Frame.open(title, success_text: success, failure_text: failure) do
    @system.call(
      yarn: -&gt; { yarn(verbose) },
      npm: -&gt; { npm(verbose) }
    )
  end
end
```
</p></details>

---

## Includes

- SmartProperties
