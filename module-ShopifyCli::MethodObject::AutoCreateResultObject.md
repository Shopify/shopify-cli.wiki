
- [Instance Methods](#instance-methods)
  - [call](#call)

## Instance Methods

### call
`call(*args, **kwargs)`
invokes the original `call` implementation and wraps its return value into a
result object.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/method_object.rb, line 55
def call(*args, **kwargs)
  Result.wrap { super(*args, **kwargs) }.call
end
```
</p></details>

---
