Implements a container for wrapping an error value. In many cases, the error
value is going to be an exception but other values are fully supported:

    Failure
      .new(RuntimeError.new("Something went wrong"))
      .error # => RuntimeError.new

    Failure
      .new("Something went wrong")
      .error # => "Something went wrong"

`Failure` does not support transformations with `then` and `map`. When any of
these two methods is invoked on a `Failure`, the `Failure` itself is returned
unless it is rescued from or unwrapped. This enables the caller to build
optimistic transformation chains and defer error handling:

    Failure
      .new(nil)
      .then { |json| JSON.parse(json) }                      # Ignored
      .then(&:with_indifferent_access)                       # Ignored
      .then { |data| data.values_at(:firstname, :lastname) } # Ignored
      .unwrap(Person.new("John", "Doe"))                     # => Person

Alternatively, we could rescue from the error and then proceed with the
remaining transformations:

    Person = Struct.new(:firstname, :lastname)
    Failure
      .new(nil)
      .then { |json| JSON.parse(json) }                      # Ignored
      .then(&:with_indifferent_access)                       # Ignored
      .rescue { {firstname: "John", lastname: "Doe" }}
      .then { |data| data.values_at(:firstname, :lastname) } # Executed
      .then { |members| Person.new(*members) }               # Executed
      .unwrap(nil)                                           # => Person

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
initializes a new `Failure` from an arbitrary value. In many cases, this value
is going to be an instance of a subclass of `Exception` but any type is
supported.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 245
def initialize(error)
  @error = error
end
```
</p></details>

---

## Instance Methods

### success?
`success?()`
always returns `false` to indicate that this result represents a failure.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 252
def success?
  false
end
```
</p></details>

---

### failure?
`failure?()`
Always returns `true` to indicate that this result represents a failure.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 259
def failure?
  true
end
```
</p></details>

---

### value
`value()`
raises an `ShopifyCli::Result::UnexpectedError` as a
`ShopifyCli::Result::Failure` does not carry a success value.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 267
def value
  raise UnexpectedFailure
end
```
</p></details>

---

### map
`map()`
is a no-op and simply returns itself. This is essential to skip transformation
steps in a chain once an error has occurred.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 275
def map
  self
end
```
</p></details>

---

### then
`then()`
is a no-op and simply returns itself. This is essential to skip transformation
steps in a chain once an error has occurred.

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 283
def then
  self
end
```
</p></details>

---

### rescue
`rescue(&block)`
can be used to recover from a failure or produce a new failure with a
different error.

    Failure
      .new("Something went wrong")
      .rescue { |msg| [msg, "but we fixed it!"].join(" "") }
      .tap do |result|
         result.success? # => true
         result.value # => "Something went wrong but we fixed it!"
      end

`rescue` is opinionated when it comes to the return value of the block. If the
return value is an `Exception` – either one that was raised or an instance of
a subclass of `Exception` – a `Failure` is returned. Any other value results
in a `Success` unless the value has been explicitly wrapped in a `Failure`:

    Failure
      .new(RuntimeError.new)
      .rescue { "All good! "}
      .success? # => true

    Failure
      .new(RuntimeError.new)
      .rescue { Failure.new("Still broken!") }
      .success? # => false

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 315
def rescue(&amp;block)
  Result.wrap(&amp;block).call(@error)
end
```
</p></details>

---

### unwrap
`unwrap(*args, &block)`
returns the fallback value specified by the caller. The fallback value can be
provided as a method argument or as a block. If a block is given, it receives
the error as its first and only argument:

    failure = Failure.new(RuntimeError.new("Something went wrong!"))

    failure.unwrap(nil) # => nil
    failure.unwrap { |e| e.message } # => "Something went wrong!"

#### Parameters

*   `*args` should be an `Array` with zero or one element
*   `&block`  should be a Proc that takes zero or one argument


#### Raises

*   `ArgumentError` if both a fallback argument and a block is provided


<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/result.rb, line 338
def unwrap(*args, &amp;block)
  raise ArgumentError, &quot;expected either a fallback value or a block&quot; unless (args.length == 1) ^ block
  block ? block.call(@error) : args.pop
end
```
</p></details>

---
