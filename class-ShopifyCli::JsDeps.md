
- [Class Methods](#class-methods)
  - [install](#install)
- [Instance Methods](#instance-methods)
  - [yarn?](#yarn)
  - [install](#install)
  - [yarn](#yarn)
  - [npm](#npm)
- [Includes](#includes)

## Class Methods

### install
`install(ctx)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/js_deps.rb, line 9
def self.install(ctx)
  new(ctx: ctx).install
end
```
</p></details>

---

## Instance Methods

### yarn?
`yarn?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/js_deps.rb, line 13
def yarn?
  File.exist?(File.join(ctx.root, &#39;yarn.lock&#39;)) &amp;&amp; CLI::Kit::System.system(&#39;which&#39;, &#39;yarn&#39;).success?
end
```
</p></details>

---

### install
`install()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/js_deps.rb, line 17
def install
  CLI::UI::Frame.open(ctx.message(&#39;node.js_deps.installing&#39;, yarn? ? &#39;yarn&#39; : &#39;npm&#39;)) do
    yarn? ? yarn : npm
  end
  ctx.done(ctx.message(&#39;node.js_deps.installed&#39;))
end
```
</p></details>

---

### yarn
`yarn()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/js_deps.rb, line 24
def yarn
  success = CLI::Kit::System.system(&#39;yarn&#39;, &#39;install&#39;, &#39;--silent&#39;, chdir: ctx.root) do |out, err|
    puts out
    err.lines.each do |e|
      puts e
    end
  end.success?
  return false unless success
  true
end
```
</p></details>

---

### npm
`npm()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/js_deps.rb, line 35
def npm
  package_json = File.join(ctx.root, &#39;package.json&#39;)
  pkg = begin
          JSON.parse(File.read(package_json))
        rescue Errno::ENOENT, Errno::ENOTDIR
          ctx.abort(ctx.message(&#39;node.js_deps.error.missing_package&#39;, package_json))
        end

  deps = %w(dependencies devDependencies).map do |key|
    pkg.fetch(key, []).keys
  end.flatten
  CLI::UI::Spinner.spin(ctx.message(&#39;node.js_deps.npm_installing_deps&#39;, deps.size)) do |spinner|
    ctx.system(&#39;npm&#39;, &#39;install&#39;, &#39;--no-audit&#39;, &#39;--no-optional&#39;, &#39;--silent&#39;, chdir: ctx.root)
    spinner.update_title(ctx.message(&#39;node.js_deps.npm_installed_deps&#39;, deps.size))
  end
rescue JSON::ParserError
  ctx.puts(
    ctx.message(&#39;node.js_deps.error.invalid_package&#39;, File.read(File.join(path, &#39;package.json&#39;))),
    error: true
  )
  raise ShopifyCli::AbortSilent
end
```
</p></details>

---

## Includes

- SmartProperties
