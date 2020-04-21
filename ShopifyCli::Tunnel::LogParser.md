class ShopifyCli::Tunnel::LogParser
========================

- [Attributes](#attributes)
- [Class Methods](#class-methods)
  - [new](#new)
- [Instance Methods](#instance-methods)
  - [parse](#parse)
  - [parse_url](#parse_url)
  - [parse_account](#parse_account)
  - [error](#error)

# Attributes
- `url` 
- `account` 

# Class Methods

---
### new
`new(log_path)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/tunnel.rb, line 82
def initialize(log_path)
  @log_path = log_path
  counter = 0
  while counter &lt; TIMEOUT
    parse
    return if url
    counter += 1
    sleep(1)
  end

  raise FetchUrlError, &quot;Unable to fetch external url&quot; unless url
end
```
</p></details>

# Instance Methods

---
### parse
`parse()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/tunnel.rb, line 95
def parse
  @log = File.read(@log_path)
  unless error.empty?
    raise NgrokError, error.first
  end
  parse_account
  parse_url
end
```
</p></details>

---
### parse_url
`parse_url()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/tunnel.rb, line 104
def parse_url
  @url, _ = @log.match(/msg=&quot;started tunnel&quot;.*url=(https:\/\/.+)/)&amp;.captures
end
```
</p></details>

---
### parse_account
`parse_account()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/tunnel.rb, line 108
def parse_account
  @account, _ = @log.match(/AccountName:([\w\s]+) SessionDuration/)&amp;.captures
end
```
</p></details>

---
### error
`error()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/tunnel.rb, line 112
def error
  @log.scan(/msg=&quot;command failed&quot; err=&quot;([^&quot;]+)&quot;/).flatten
end
```
</p></details>
