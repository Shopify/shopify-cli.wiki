class ShopifyCli::ProcessSupervision
========================

- [Constants](#constants)
- [Attributes](#attributes)
- [Class Methods](#class-methods)
  - [for_ident](#for_ident)
  - [start](#start)
  - [stop](#stop)
  - [running?](#running)
  - [new](#new)
- [Instance Methods](#instance-methods)
  - [stop](#stop)
  - [alive?](#alive)
  - [unlink](#unlink)
  - [write](#write)

# Constants
- `DebriefableError` 
- `RUN_DIR` 

# Attributes
- `identifier` 
- `pid` 
- `time` 
- `pid_path` 
- `log_path` 

# Class Methods

---
### for_ident
`for_ident(identifier)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/process_supervision.rb, line 11
def for_ident(identifier)
  pid, time = File.read(File.join(RUN_DIR, &quot;#{identifier}.pid&quot;)).split(&#39;:&#39;)
  new(identifier, pid: Integer(pid), time: time)
rescue Errno::ENOENT
  nil
end
```
</p></details>

---
### start
`start(identifier, args)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/process_supervision.rb, line 18
def start(identifier, args)
  return for_ident(identifier) if running?(identifier)
  fork do
    pid_file = new(identifier, pid: Process.pid)
    pid_file.write
    STDOUT.reopen(pid_file.log_path, &quot;w&quot;)
    STDERR.reopen(pid_file.log_path, &quot;w&quot;)
    STDIN.reopen(&quot;/dev/null&quot;, &quot;r&quot;)
    Process.setsid
    exec(*args)
  end
  sleep(0.1)
  for_ident(identifier)
end
```
</p></details>

---
### stop
`stop(identifier)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/process_supervision.rb, line 33
def stop(identifier)
  process = for_ident(identifier)
  return false unless process
  process.stop
end
```
</p></details>

---
### running?
`running?(identifier)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/process_supervision.rb, line 39
def running?(identifier)
  process = for_ident(identifier)
  return false unless process
  process.alive?
end
```
</p></details>

---
### new
`new(identifier, pid:, time: Time.now.strftime('%s'))`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/process_supervision.rb, line 46
def initialize(identifier, pid:, time: Time.now.strftime(&#39;%s&#39;))
  @identifier = identifier
  @pid = pid
  @time = time
  @pid_path = File.join(RUN_DIR, &quot;#{identifier}.pid&quot;)
  @log_path = File.join(RUN_DIR, &quot;#{identifier}.log&quot;)
end
```
</p></details>

# Instance Methods

---
### stop
`stop()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/process_supervision.rb, line 54
def stop
  unlink
  kill_proc
  true
rescue
  false
end
```
</p></details>

---
### alive?
`alive?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/process_supervision.rb, line 62
def alive?
  stat(pid)
end
```
</p></details>

---
### unlink
`unlink()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/process_supervision.rb, line 66
def unlink
  File.unlink(pid_path)
  File.unlink(log_path)
  nil
rescue Errno::ENOENT
  nil
end
```
</p></details>

---
### write
`write()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/process_supervision.rb, line 74
def write
  FileUtils.mkdir_p(File.dirname(pid_path))
  File.write(pid_path, &quot;#{pid}:#{time}&quot;)
end
```
</p></details>
