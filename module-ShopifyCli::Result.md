Result::Success and Result::Failure are containers for wrapping the result of
an action.

- [Class Methods](#class-methods)
  - [success](#success)
  - [failure](#failure)
  - [wrap](#wrap)

## Class Methods

### success
`success(value)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 106
def self.success(value)
  Result::Success.new(value)
end
```
</p></details>

---

### failure
`failure(error)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 110
def self.failure(error)
  Result::Failure.new(error)
end
```
</p></details>

---

### wrap
`wrap(*args, &block)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 114
def self.wrap(*args, &amp;block)
  raise ArgumentError, &quot;expected either a value or a block&quot; unless args.one? ^ block

  if args.one?
    args.pop.yield_self do |value|
      case value
      when Result::Success, Result::Failure
        value
      when Exception
        Result.failure(value)
      else
        Result.success(value)
      end
    end
  else
    -&gt;(value = nil) do
      begin
        wrap(block.call(value))
      rescue =&gt; error
        wrap(error)
      end
    end
  end
end
```
</p></details>

---
