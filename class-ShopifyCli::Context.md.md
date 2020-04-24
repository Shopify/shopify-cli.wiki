
- [Attributes](#attributes)
- [Class Methods](#class-methods)
  - [new](#new)
- [Instance Methods](#instance-methods)
  - [os](#os)
  - [mac?](#mac)
  - [linux?](#linux)
  - [system?](#system)
  - [development?](#development)
  - [testing?](#testing)
  - [ci?](#ci)
  - [getenv](#getenv)
  - [setenv](#setenv)
  - [write](#write)
  - [rename](#rename)
  - [rm](#rm)
  - [rm_r](#rm_r)
  - [mkdir_p](#mkdir_p)
  - [open_url!](#open_url!)
  - [print_task](#print_task)
  - [puts](#puts)
  - [done](#done)
  - [abort](#abort)
  - [debug](#debug)
  - [uname](#uname)
  - [spawn](#spawn)
  - [system](#system)
  - [capture2](#capture2)
  - [capture2e](#capture2e)
  - [capture3](#capture3)
  - [on_siginfo](#on_siginfo)

## Attributes
- `root` 
- `env` 

## Class Methods

### new
`new(root: Dir.pwd, env: ($original_env || ENV).clone)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 10
def initialize(root: Dir.pwd, env: ($original_env || ENV).clone)
end
```
</p></details>

---

## Instance Methods

### os
`os()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 13
def os
  return :mac if mac?
  return :linux if linux?
end
```
</p></details>

---

### mac?
`mac?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 18
def mac?
  /Darwin/.match(uname)
end
```
</p></details>

---

### linux?
`linux?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 22
def linux?
  /Linux/.match(uname)
end
```
</p></details>

---

### system?
`system?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 26
def system?
  ShopifyCli::INSTALL_DIR == ShopifyCli::ROOT
end
```
</p></details>

---

### development?
`development?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 30
def development?
  !system? &amp;&amp; !testing?
end
```
</p></details>

---

### testing?
`testing?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 34
def testing?
  ci? || ENV[&#39;TEST&#39;]
end
```
</p></details>

---

### ci?
`ci?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 38
def ci?
  ENV[&#39;CI&#39;]
end
```
</p></details>

---

### getenv
`getenv(name)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 42
def getenv(name)
  v = @env[name]
  v == &#39;&#39; ? nil : v
end
```
</p></details>

---

### setenv
`setenv(key, value)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 47
def setenv(key, value)
  @env[key] = value
end
```
</p></details>

---

### write
`write(fname, content)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 51
def write(fname, content)
  File.write(File.join(root, fname), content)
end
```
</p></details>

---

### rename
`rename(*args)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 55
def rename(*args)
  File.rename(*args)
end
```
</p></details>

---

### rm
`rm(*args)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 59
def rm(*args)
  FileUtils.rm(*args)
end
```
</p></details>

---

### rm_r
`rm_r(*args)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 63
def rm_r(*args)
  FileUtils.rm_r(*args)
end
```
</p></details>

---

### mkdir_p
`mkdir_p(*args)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 67
def mkdir_p(*args)
  FileUtils.mkdir_p(*args)
end
```
</p></details>

---

### open_url!
`open_url!(uri)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 71
def open_url!(uri)
  return system(&quot;open &#39;#{uri}&#39;&quot;) if mac?
  help = &lt;&lt;~OPEN
    Please open {{green:#{uri}}} in your browser
  OPEN
  puts(help)
end
```
</p></details>

---

### print_task
`print_task(text)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 79
def print_task(text)
  puts &quot;{{yellow:*}} #{text}&quot;
end
```
</p></details>

---

### puts
`puts(*args)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 83
def puts(*args)
  Kernel.puts(CLI::UI.fmt(*args))
end
```
</p></details>

---

### done
`done(string)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 87
def done(string)
  puts(&quot;{{v}} #{string}&quot;)
end
```
</p></details>

---

### abort
`abort(string)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 91
def abort(string)
  raise ShopifyCli::Abort, &quot;{{x}} #{string}&quot;
end
```
</p></details>

---

### debug
`debug(string)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 95
def debug(string)
  puts(&quot;{{red:DEBUG}} #{string}&quot;) if getenv(&#39;DEBUG&#39;)
end
```
</p></details>

---

### uname
`uname(flag: 'a')`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 99
def uname(flag: &#39;a&#39;)
  @uname ||= capture2(&quot;uname -#{flag}&quot;)[0].strip
end
```
</p></details>

---

### spawn
`spawn(*args, **kwargs)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 103
def spawn(*args, **kwargs)
  Kernel.spawn(@env, *args, **kwargs)
end
```
</p></details>

---

### system
`system(*args, **kwargs)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 107
def system(*args, **kwargs)
  CLI::Kit::System.system(*args, env: @env, **kwargs)
end
```
</p></details>

---

### capture2
`capture2(*args, **kwargs)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 111
def capture2(*args, **kwargs)
  CLI::Kit::System.capture2(*args, env: @env, **kwargs)
end
```
</p></details>

---

### capture2e
`capture2e(*args, **kwargs)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 115
def capture2e(*args, **kwargs)
  CLI::Kit::System.capture2e(*args, env: @env, **kwargs)
end
```
</p></details>

---

### capture3
`capture3(*args, **kwargs)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 119
def capture3(*args, **kwargs)
  CLI::Kit::System.capture3(*args, env: @env, **kwargs)
end
```
</p></details>

---

### on_siginfo
`on_siginfo() { || ... }`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 123
def on_siginfo
  fork do
    begin
      r, w = IO.pipe
      @signal = false
      trap(&#39;SIGINFO&#39;) do
        @signal = true
        w.write(0)
      end
      while r.read(1)
        next unless @signal
        @signal = false
        yield
      end
    rescue Interrupt
      exit(0)
    end
  end
end
```
</p></details>

---
