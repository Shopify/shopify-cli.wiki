
- [Instance Methods](#instance-methods)
  - [call](#call)
  - [to_proc](#to_proc)

## Instance Methods

### call
`call(*args, **kwargs, &block)`
creates a new instance and invokes `call`. Any positional argument is forward
to `call`. Keyword arguments are either forwarded to the initializer or to
`call`. If the keyword argument matches the name of property, it is forwarded
to the initializer, otherwise to call.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/method_object.rb, line 67
def call(*args, **kwargs, &amp;block)
  properties.keys.yield_self do |properties|
    new(**kwargs.slice(*properties))
      .call(*args, **kwargs.slice(*(kwargs.keys - properties)), &amp;block)
  end
end
```
</p></details>

---

### to_proc
`to_proc()`
returns a proc that invokes `call` with all arguments it receives when called
itself.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/method_object.rb, line 78
def to_proc
  method(:call).to_proc
end
```
</p></details>

---
