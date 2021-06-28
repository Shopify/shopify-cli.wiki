
- [Instance Methods](#instance-methods)
  - [call](#call)

## Instance Methods

### call
`call(*args, **kwargs, &block)`
invokes the original `call` implementation and wraps its return value into a
result object.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/method_object.rb, line 55
def call(*args, **kwargs, &amp;block)
  Result.wrap { kwargs.any? ? super(*args, **kwargs, &amp;block) : super(*args, &amp;block) }.call
end
```
</p></details>

---
