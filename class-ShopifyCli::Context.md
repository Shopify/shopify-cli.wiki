Context captures a lot about the current running command. It captures the
environment, output, system and file operations. It is useful to have the
context especially in tests so that you have a single access point to these
resoures.

- [Attributes](#attributes)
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
  - [system](#system)
  - [capture2](#capture2)
  - [capture2e](#capture2e)
  - [capture3](#capture3)
  - [on_siginfo](#on_siginfo)

## Attributes
- `root` is the directory root that the current command is running in. If you want to
simulate a `cd` for the file operations, you can change this variable.

- `env` is an accessor for environment variables. These variables are also added to
any command run by the context.


## Instance Methods

### os
`os()`
will return which operating system that the cli is running on [:mac, :linux]

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 26
def os
  host = uname
  return :mac if /darwin/.match(host)
  return :linux if /linux/.match(host)
end
```
</p></details>

---

### mac?
`mac?()`
will return true if the cli is running on an apple computer.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 33
def mac?
  os == :mac
end
```
</p></details>

---

### linux?
`linux?()`
will return true if the cli is running on a linux distro

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 38
def linux?
  os == :linux
end
```
</p></details>

---

### system?
`system?()`
will return true if the cli is being run from an installation, and not a
development instance. See `#development?` for checking for development
environment.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 45
def system?
  ShopifyCli::INSTALL_DIR == ShopifyCli::ROOT
end
```
</p></details>

---

### development?
`development?()`
will return true if the cli is running on your development instance.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 51
def development?
  !system? &amp;&amp; !testing?
end
```
</p></details>

---

### testing?
`testing?()`
will return true while tests are running, either locally or on CI

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 56
def testing?
  ci? || ENV[&#39;TEST&#39;]
end
```
</p></details>

---

### ci?
`ci?()`
will return true if the cli is being tested on CI

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 62
def ci?
  ENV[&#39;CI&#39;]
end
```
</p></details>

---

### getenv
`getenv(name)`
get a environment variable value by name.

#### Parameters
*   `name` - the name of the environment variable that you want to fetch


#### Returns
*   `value` - will return the value, or nil if the variable does not exist


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 74
def getenv(name)
  v = @env[name]
  v == &#39;&#39; ? nil : v
end
```
</p></details>

---

### setenv
`setenv(key, value)`
set a environment variable value by name.

#### Parameters
*   `key` - the name of the environment variable that you want to set
*   `value` - the value of the variable


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 85
def setenv(key, value)
  @env[key] = value
end
```
</p></details>

---

### write
`write(fname, content)`
will write/overwrite a file with the provided contents, relative to the
context root

#### Parameters
*   `fname` - filename of the file that you are writing, relative to root.
*   `content` - the body contents of the file that you are writing


#### Example

    @ctx.write('new.txt', 'hello world')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 99
def write(fname, content)
  File.write(File.join(root, fname), content)
end
```
</p></details>

---

### rename
`rename(from, to)`
will rename a file from one place to another, all relative to the command root

#### Parameters
*   `from` - the path of the original file
*   `to` - the destination path


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 109
def rename(from, to)
  File.rename(File.join(root, from), File.join(root, to))
end
```
</p></details>

---

### rm
`rm(fname)`
will remove a plain file from the FS, the filepath is relative to the command
root.

#### Parameters
*   `fname` - the file path relative to the context root to remove from the FS


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 119
def rm(fname)
  FileUtils.rm(File.join(root, fname))
end
```
</p></details>

---

### rm_r
`rm_r(fname)`
will remove a directory from the FS, the filepath is relative to the command
root.

#### Parameters
*   `fname` - the file path to a directory, relative to the context root to
    remove from the FS


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 129
def rm_r(fname)
  FileUtils.rm_r(File.join(root, fname))
end
```
</p></details>

---

### mkdir_p
`mkdir_p(path)`
will create a directory, recursively if it does not exist. So if you create a
directory `foo/bar/dun`, this will also create the directories `foo` and
`foo/bar` if they do not exist.

#### Parameters
*   `path` - file path of the directory that you want to create


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 140
def mkdir_p(path)
  FileUtils.mkdir_p(path)
end
```
</p></details>

---

### open_url!
`open_url!(uri)`
will open a url in a browser if that functionality is available, otherwise it
will simply output to the console a link for the user to either copy/paste or
click on.

#### Parameters
*   `uri` - a http URI to open in a browser


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 151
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
will output a message, prefixed by a yellow star, indicating that task
started.

#### Parameters
*   `text` - a string message to output


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 165
def print_task(text)
  puts &quot;{{yellow:*}} #{text}&quot;
end
```
</p></details>

---

### puts
`puts(*args)`
a wrapper around Kernel.puts to allow for easy formatting

#### Parameters
*   `text` - a string message to output


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 174
def puts(*args)
  Kernel.puts(CLI::UI.fmt(*args))
end
```
</p></details>

---

### done
`done(text)`
outputs a message, prefixed by a checkmark indicating that something completed

#### Parameters
*   `text` - a string message to output


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 183
def done(text)
  puts(&quot;{{v}} #{text}&quot;)
end
```
</p></details>

---

### abort
`abort(text)`
aborts the current running command and outputs an error message, prefixed by a
red x

#### Parameters
*   `text` - a string message to output


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 193
def abort(text)
  raise ShopifyCli::Abort, &quot;{{x}} #{text}&quot;
end
```
</p></details>

---

### debug
`debug(text)`
outputs a message, prefixed by a red `DEBUG` tag. This will only output to the
console if you have `DEBUG=1` set in your shell environment.

#### Parameters
*   `text` - a string message to output


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 203
def debug(text)
  puts(&quot;{{red:DEBUG}} #{text}&quot;) if getenv(&#39;DEBUG&#39;)
end
```
</p></details>

---

### uname
`uname()`
will grab the host info of the computer running the cli. This indicates the
computer architecture and operating system

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 209
def uname
  @uname ||= RbConfig::CONFIG[&quot;host&quot;]
end
```
</p></details>

---

### system
`system(*args, **kwargs)`
Execute a command in the user's environment Outputs result of the command
without capturing it

#### Parameters
*   `*args`: A splat of arguments evaluated as a command. (e.g. `'rm', folder`
    is equivalent to `rm #{folder}`)
*   `**kwargs`: additional keyword arguments to pass to Process.spawn


#### Returns
*   `status`: boolean success status of the command execution


#### Usage

    stat = @ctx.system('ls', 'a_folder')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 227
def system(*args, **kwargs)
  CLI::Kit::System.system(*args, env: @env, **kwargs)
end
```
</p></details>

---

### capture2
`capture2(*args, **kwargs)`
Execute a command in the user's environment This is meant to be largely
equivalent to backticks, only with the env passed in. Captures the results of
the command without output to the console

#### Parameters
*   `*args`: A splat of arguments evaluated as a command. (e.g. `'rm', folder`
    is equivalent to `rm #{folder}`)
*   `**kwargs`: additional arguments to pass to Open3.capture2


#### Returns
*   `output`: output (STDOUT) of the command execution
*   `status`: boolean success status of the command execution


#### Usage

    out, stat = @ctx.capture2('ls', 'a_folder')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 247
def capture2(*args, **kwargs)
  CLI::Kit::System.capture2(*args, env: @env, **kwargs)
end
```
</p></details>

---

### capture2e
`capture2e(*args, **kwargs)`
Execute a command in the user's environment This is meant to be largely
equivalent to backticks, only with the env passed in. Captures the results of
the command without output to the console

#### Parameters
*   `*args`: A splat of arguments evaluated as a command. (e.g. `'rm', folder`
    is equivalent to `rm #{folder}`)
*   `**kwargs`: additional arguments to pass to Open3.capture2e


#### Returns
*   `output`: output (STDOUT merged with STDERR) of the command execution
*   `status`: boolean success status of the command execution


#### Usage

    out_and_err, stat = @ctx.capture2e('ls', 'a_folder')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 267
def capture2e(*args, **kwargs)
  CLI::Kit::System.capture2e(*args, env: @env, **kwargs)
end
```
</p></details>

---

### capture3
`capture3(*args, **kwargs)`
Execute a command in the user's environment This is meant to be largely
equivalent to backticks, only with the env passed in. Captures the results of
the command without output to the console

#### Parameters
*   `*args`: A splat of arguments evaluated as a command. (e.g. `'rm', folder`
    is equivalent to `rm #{folder}`)
*   `**kwargs`: additional arguments to pass to Open3.capture3


#### Returns
*   `output`: STDOUT of the command execution
*   `error`: STDERR of the command execution
*   `status`: boolean success status of the command execution


#### Usage

    out, err, stat = @ctx.capture3('ls', 'a_folder')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 288
def capture3(*args, **kwargs)
  CLI::Kit::System.capture3(*args, env: @env, **kwargs)
end
```
</p></details>

---

### on_siginfo
`on_siginfo() { || ... }`
captures the info signal (ctrl-T) and provide a handler to it.

#### Example

    @ctx.on_siginfo do
      @ctx.open_url!("http://google.com")
    end

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 300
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
