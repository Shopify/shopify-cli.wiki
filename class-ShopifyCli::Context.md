Context captures a lot about the current running command. It captures the
environment, output, system and file operations. It is useful to have the
context especially in tests so that you have a single access point to these
resoures.

- [Constants](#constants)
- [Attributes](#attributes)
- [Class Methods](#class-methods)
  - [load_messages](#load_messages)
  - [message](#message)
- [Instance Methods](#instance-methods)
  - [os](#os)
  - [mac?](#mac)
  - [linux?](#linux)
  - [windows?](#windows)
  - [unknown_os?](#unknown_os)
  - [tty?](#tty)
  - [system?](#system)
  - [development?](#development)
  - [testing?](#testing)
  - [ci?](#ci)
  - [debug?](#debug)
  - [getenv](#getenv)
  - [setenv](#setenv)
  - [write](#write)
  - [read](#read)
  - [binread](#binread)
  - [binwrite](#binwrite)
  - [chdir](#chdir)
  - [dir_exist?](#dir_exist)
  - [file_exist?](#file_exist)
  - [cp_r](#cp_r)
  - [cp](#cp)
  - [rename](#rename)
  - [rm](#rm)
  - [rm_r](#rm_r)
  - [rm_rf](#rm_rf)
  - [mkdir_p](#mkdir_p)
  - [open_url!](#open_url!)
  - [open_browser_url!](#open_browser_url!)
  - [print_task](#print_task)
  - [puts](#puts)
  - [warn](#warn)
  - [done](#done)
  - [abort](#abort)
  - [debug](#debug)
  - [message](#message)
  - [uname](#uname)
  - [system](#system)
  - [capture2](#capture2)
  - [capture2e](#capture2e)
  - [capture3](#capture3)
  - [on_siginfo](#on_siginfo)
  - [which](#which)
  - [new_version](#new_version)
  - [executable_file_extension](#executable_file_extension)

## Constants
- `GEM_LATEST_URI` 
- `VERSION_CHECK_SECTION` 
- `LAST_CHECKED_AT_FIELD` 
- `VERSION_CHECK_INTERVAL` 

## Attributes
- `messages` 
- `root` is the directory root that the current command is running in. If you want to
simulate a `cd` for the file operations, you can change this variable.

- `env` is an accessor for environment variables. These variables are also added to
any command run by the context.


## Class Methods

### load_messages
`load_messages(messages)`
adds a new set of messages to be used by the CLI. The messages are expected to
be a hash of symbols, and multiple levels are allowed. When fetching messages
a dot notation is used to separate different levels. See Context::message for
more information.

#### Parameters
*   `messages` - Hash containing the new keys to register


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 30
def load_messages(messages)
  @messages ||= {}
  @messages = @messages.merge(messages) do |key|
    Context.new.abort(&quot;Message key &#39;#{key}&#39; already exists and cannot be registered&quot;) if @messages.key?(key)
  end
end
```
</p></details>

---

### message
`message(key, *params)`
returns the user-facing messages for the given key. Returns the key if no
message is available.

#### Parameters
*   `key` - a symbol representing the message
*   `params` - the parameters to format the string with


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 42
def message(key, *params)
  key_parts = key.split(&quot;.&quot;).map(&amp;:to_sym)
  str = Context.messages.dig(*key_parts)
  str ? str % params : key
end
```
</p></details>

---

## Instance Methods

### os
`os()`
will return which operating system that the cli is running on [:mac, :linux]

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 62
def os
  host = uname
  return :mac if /darwin/i.match(host)
  return :windows if /mswin|mingw|cygwin/i.match(host)
  return :linux if /linux|bsd/i.match(host)
  :unknown
end
```
</p></details>

---

### mac?
`mac?()`
will return true if the cli is running on an apple computer.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 71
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
# File lib/shopify-cli/context.rb, line 76
def linux?
  os == :linux
end
```
</p></details>

---

### windows?
`windows?()`
will return true if the cli is running on Windows

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 81
def windows?
  os == :windows
end
```
</p></details>

---

### unknown_os?
`unknown_os?()`
will return true if the os is unknown

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 86
def unknown_os?
  os == :unknown
end
```
</p></details>

---

### tty?
`tty?()`
will return true if being launched from a tty

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 91
def tty?
  $stdin.tty? &amp;&amp; !testing?
end
```
</p></details>

---

### system?
`system?()`
will return true if the cli is being run from an installation, and not a
development instance. The gem installation will not have a 'test' directory.
See `#development?` for checking for development environment.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 99
def system?
  !Dir.exist?(File.join(ShopifyCli::ROOT, &quot;test&quot;))
end
```
</p></details>

---

### development?
`development?()`
will return true if the cli is running on your development instance.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 105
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
# File lib/shopify-cli/context.rb, line 110
def testing?
  ci? || ENV[&quot;TEST&quot;]
end
```
</p></details>

---

### ci?
`ci?()`
will return true if the cli is being tested on CI

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 116
def ci?
  ENV[&quot;CI&quot;]
end
```
</p></details>

---

### debug?
`debug?()`
will return true if the cli is running with the DEBUG flag

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 122
def debug?
  getenv(&quot;DEBUG&quot;)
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
# File lib/shopify-cli/context.rb, line 134
def getenv(name)
  v = @env[name]
  v == &quot;&quot; ? nil : v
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
# File lib/shopify-cli/context.rb, line 145
def setenv(key, value)
  @env[key] = value
end
```
</p></details>

---

### write
`write(fname, content)`
will write/overwrite a file with the provided contents, relative to the
context root unless the file path is absolute.

#### Parameters
*   `fname` - filename of the file that you are writing, relative to root
    unless it is absolute.
*   `content` - the body contents of the file that you are writing


#### Example

    @ctx.write('new.txt', 'hello world')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 160
def write(fname, content)
  File.write(ctx_path(fname), content)
end
```
</p></details>

---

### read
`read(fname)`
will read a file relative to the context root unless the file path is
absolute.

#### Parameters
*   `fname` - filename of the file that you are reading, relative to root
    unless it is absolute.


#### Example

    @ctx.read('file.txt')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 173
def read(fname)
  File.read(ctx_path(fname))
end
```
</p></details>

---

### binread
`binread(fname)`
will read a binary file relative to the context root unless the file path is
absolute.

#### Parameters
*   `fname` - filename of the file that you are reading, relative to root
    unless it is absolute.


#### Example

    @ctx.read('binary.out')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 186
def binread(fname)
  File.binread(ctx_path(fname))
end
```
</p></details>

---

### binwrite
`binwrite(fname, content)`
will write/overwrite a binary file with the provided contents, relative to the
context root unless the file path is absolute.

#### Parameters
*   `fname` - filename of the file that you are writing, relative to root
    unless it is absolute.
*   `content` - the body contents of the file that you are writing


#### Example

    @ctx.binwrite('binary.out', 'ASCII-8BIT encoded binary')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 201
def binwrite(fname, content)
  File.binwrite(ctx_path(fname), content)
end
```
</p></details>

---

### chdir
`chdir(path)`
will change directories and update the root, the filepath is relative to the
command root unless absolute

#### Parameters
*   `path` - the file path to a directory, relative to the context root to
    remove from the FS


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 210
def chdir(path)
  Dir.chdir(ctx_path(path))
  self.root = ctx_path(path)
end
```
</p></details>

---

### dir_exist?
`dir_exist?(path)`
checks if a directory exists, the filepath is relative to the command root
unless absolute

#### Parameters
*   `path` - the file path to a directory, relative to the context root to
    remove from the FS


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 220
def dir_exist?(path)
  Dir.exist?(ctx_path(path))
end
```
</p></details>

---

### file_exist?
`file_exist?(path)`
checks if a file exists, the filepath is relative to the command root unless
absolute

#### Parameters
*   `path` - the file path to a file, relative to the context root to remove
    from the FS


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 229
def file_exist?(path)
  File.exist?(ctx_path(path))
end
```
</p></details>

---

### cp_r
`cp_r(from, to)`
will recursively copy a directory from the FS, the filepath is relative to the
command root unless absolute

#### Parameters
*   `from` - the path of the original file
*   `to` - the destination path


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 240
def cp_r(from, to)
  FileUtils.cp_r(ctx_path(from), ctx_path(to))
end
```
</p></details>

---

### cp
`cp(from, to)`
will copy a directory from the FS, the filepath is relative to the command
root unless absolute

#### Parameters
*   `from` - the path of the original file
*   `to` - the destination path


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 251
def cp(from, to)
  FileUtils.cp(ctx_path(from), ctx_path(to))
end
```
</p></details>

---

### rename
`rename(from, to)`
will rename a file from one place to another, relative to the command root
unless the path is absolute.

#### Parameters
*   `from` - the path of the original file
*   `to` - the destination path


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 262
def rename(from, to)
  File.rename(ctx_path(from), ctx_path(to))
end
```
</p></details>

---

### rm
`rm(fname)`
will remove a plain file from the FS, the filepath is relative to the command
root unless absolute.

#### Parameters
*   `fname` - the file path relative to the context root to remove from the FS


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 272
def rm(fname)
  FileUtils.rm(ctx_path(fname))
end
```
</p></details>

---

### rm_r
`rm_r(fname)`
will remove a directory from the FS, the filepath is relative to the command
root unless absolute

#### Parameters
*   `fname` - the file path to a directory, relative to the context root to
    remove from the FS


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 282
def rm_r(fname)
  FileUtils.rm_r(ctx_path(fname))
end
```
</p></details>

---

### rm_rf
`rm_rf(fname)`
will force remove a directory from the FS, the filepath is relative to the
command root unless absolute

#### Parameters
*   `fname` - the file path to a directory, relative to the context root to
    remove from the FS


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 292
def rm_rf(fname)
  FileUtils.rm_rf(ctx_path(fname))
end
```
</p></details>

---

### mkdir_p
`mkdir_p(path)`
will create a directory, recursively if it does not exist. So if you create a
directory `foo/bar/dun`, this will also create the directories `foo` and
`foo/bar` if they do not exist. The path will be made relative to the command
root unless absolute

#### Parameters
*   `path` - file path of the directory that you want to create


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 304
def mkdir_p(path)
  FileUtils.mkdir_p(path)
end
```
</p></details>

---

### open_url!
`open_url!(uri)`
will output to the console a link for the user to either copy/paste or click
on.

#### Parameters
*   `uri` - a http URI to open in a browser


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 314
def open_url!(uri)
  help = message(&quot;core.context.open_url&quot;, uri)
  puts(help)
end
```
</p></details>

---

### open_browser_url!
`open_browser_url!(uri)`
will output to the console a link for the user to either copy/paste or click
on.

#### Parameters
*   `uri` - a http URI to open in a browser


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 325
def open_browser_url!(uri)
  if tty?
    if linux? &amp;&amp; which(&quot;xdg-open&quot;)
      system(&quot;xdg-open&quot;, uri.to_s)
    elsif windows?
      system(&quot;start&quot;, uri.to_s)
    elsif mac?
      system(&quot;open&quot;, uri.to_s)
    else
      open_url!(uri)
    end
  else
    open_url!(uri)
  end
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
# File lib/shopify-cli/context.rb, line 347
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
# File lib/shopify-cli/context.rb, line 356
def puts(*args)
  Kernel.puts(CLI::UI.fmt(*args))
end
```
</p></details>

---

### warn
`warn(*args)`
a wrapper around Kernel.warn to allow for easy formatting

#### Parameters
*   `text` - a string message to output


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 365
def warn(*args)
  Kernel.warn(CLI::UI.fmt(*args))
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
# File lib/shopify-cli/context.rb, line 374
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
# File lib/shopify-cli/context.rb, line 384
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
# File lib/shopify-cli/context.rb, line 394
def debug(text)
  puts(&quot;{{red:DEBUG}} #{text}&quot;) if debug?
end
```
</p></details>

---

### message
`message(key, *params)`
proxy call to Context.message.

#### Parameters
*   `key` - a symbol representing the message
*   `params` - the parameters to format the string with


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 403
def message(key, *params)
  Context.message(key, *params)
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
# File lib/shopify-cli/context.rb, line 409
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
*   `status`: The `Process::Status` result of the command execution.


#### Usage

    stat = @ctx.system('ls', 'a_folder')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 427
def system(*args, **kwargs)
  process_status = CLI::Kit::System.system(*args, env: @env, **kwargs)
  unless process_status.success?
    abort(&quot;System call failed: #{args.join(&quot; &quot;)}&quot;)
  end
  process_status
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
# File lib/shopify-cli/context.rb, line 451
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
# File lib/shopify-cli/context.rb, line 471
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
# File lib/shopify-cli/context.rb, line 492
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
# File lib/shopify-cli/context.rb, line 504
def on_siginfo
  # Reset any previous SIGINFO handling we had so the only action we take is the given block
  trap(&quot;INFO&quot;, &quot;DEFAULT&quot;)

  fork do
    begin
      r, w = IO.pipe
      @signal = false
      trap(&quot;SIGINFO&quot;) do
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

### which
`which(cmd)`
Checks if the given command exists in the system

#### Parameters
*   `cmd`: The command to test


#### Returns The path of the executable if it is found

@todo This is currently a duplicate of CLI::Kit::System.which() - we should
make that method public when we make
    Kit changes and make this a wrapper instead.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 537
def which(cmd)
  exts = ENV[&quot;PATHEXT&quot;] ? ENV[&quot;PATHEXT&quot;].split(&quot;;&quot;) : [&quot;&quot;]
  ENV[&quot;PATH&quot;].split(File::PATH_SEPARATOR).each do |path|
    exts.each do |ext|
      exe = File.join(File.expand_path(path), &quot;#{cmd}#{ext}&quot;)
      return exe if File.executable?(exe) &amp;&amp; !File.directory?(exe)
    end
  end

  nil
end
```
</p></details>

---

### new_version
`new_version()`
Checks if there's a newer version of the CLI available and returns version
string if this should be conveyed to the user (i.e., if it's been over 24
hours since last check)

#### Parameters

#### Returns
*   `version`: string of newer version available, IFF new version is available
    AND it's time to inform user,
        : nil otherwise


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 558
def new_version
  if (time_of_last_check + VERSION_CHECK_INTERVAL) &lt; (now = Time.now.to_i)
    update_time_of_last_check(now)
    latest_version = retrieve_latest_gem_version
    latest_version unless latest_version == ShopifyCli::VERSION
  end
end
```
</p></details>

---

### executable_file_extension
`executable_file_extension(ext = ".exe")`
Returns file extension depending on OS since windows has multiple extensions,
the default is .exe unless otherwise specified

#### Parameters
*   ext: optional extension for windows file


#### Returns
*   ext: string for file extension on windows
        : empty string otherwise


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/context.rb, line 575
def executable_file_extension(ext = &quot;.exe&quot;)
  if windows?
    ext
  else
    &quot;&quot;
  end
end
```
</p></details>

---
