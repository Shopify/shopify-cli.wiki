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
# File lib/shopify-cli/js_deps.rb, line 23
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
# File lib/shopify-cli/js_deps.rb, line 38
def install(verbose = false)
  CLI::UI::Frame.open(ctx.message(&#39;core.js_deps.installing&#39;, yarn? ? &#39;yarn&#39; : &#39;npm&#39;)) do
    yarn? ? yarn(verbose) : npm(verbose)
  end
  ctx.done(ctx.message(&#39;core.js_deps.installed&#39;))
end
```
</p></details>

---

## Includes

- SmartProperties
