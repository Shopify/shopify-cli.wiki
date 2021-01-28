Implements a container for wrapping the result of a failed action.

- [Attributes](#attributes)
- [Class Methods](#class-methods)
  - [new](#new)
- [Instance Methods](#instance-methods)
  - [success?](#success)
  - [failure?](#failure)
  - [value](#value)
  - [map](#map)
  - [then](#then)
  - [rescue](#rescue)
  - [unwrap](#unwrap)

## Attributes
- `error` 

## Class Methods

### new
`new(error)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 72
def initialize(error)
  @error = error
end
```
</p></details>

---

## Instance Methods

### success?
`success?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 76
def success?
  false
end
```
</p></details>

---

### failure?
`failure?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 80
def failure?
  true
end
```
</p></details>

---

### value
`value()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 84
def value
  raise UnexpectedFailure
end
```
</p></details>

---

### map
`map()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 88
def map
  self
end
```
</p></details>

---

### then
`then()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 92
def then
  self
end
```
</p></details>

---

### rescue
`rescue(&block)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 96
def rescue(&amp;block)
  Result.wrap(&amp;block).call(@error)
end
```
</p></details>

---

### unwrap
`unwrap(*args, &block)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 100
def unwrap(*args, &amp;block)
  raise ArgumentError, &quot;expected either a fallback value or a block&quot; unless args.one? ^ block
  block ? block.call(@error) : args.pop
end
```
</p></details>

---
