Implements a container for wrapping the result of a successful action.

- [Attributes](#attributes)
- [Class Methods](#class-methods)
  - [new](#new)
- [Instance Methods](#instance-methods)
  - [success?](#success)
  - [failure?](#failure)
  - [error](#error)
  - [map](#map)
  - [then](#then)
  - [rescue](#rescue)
  - [unwrap](#unwrap)

## Attributes
- `value` 

## Class Methods

### new
`new(value)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 22
def initialize(value)
  @value = value
end
```
</p></details>

---

## Instance Methods

### success?
`success?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 26
def success?
  true
end
```
</p></details>

---

### failure?
`failure?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 30
def failure?
  false
end
```
</p></details>

---

### error
`error()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 34
def error
  raise UnexpectedSuccess
end
```
</p></details>

---

### map
`map(&block)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 38
def map(&amp;block)
  self.then(&amp;block).tap do |result|
    return result if result.success?

    result.unwrap { |error| error }.tap do |error|
      case error
      when Exception
        raise error
      else
        raise UnexpectedFailure, error
      end
    end
  end
end
```
</p></details>

---

### then
`then(&block)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 53
def then(&amp;block)
  Result.wrap(&amp;block).call(@value)
end
```
</p></details>

---

### rescue
`rescue()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 57
def rescue
  self
end
```
</p></details>

---

### unwrap
`unwrap(*args, &block)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 61
def unwrap(*args, &amp;block)
  raise ArgumentError, &quot;expected either a fallback value or a block&quot; unless args.one? ^ block
  @value
end
```
</p></details>

---
