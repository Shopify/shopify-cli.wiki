ShopifyCli::Shopifolk contains the logic to determine if the user appears to
be a Shopify staff

The Shopifolk Feature flag will persist between runs so if the flag is enabled
or disabled, it will still be in that same state until the next class
invocation.

- [Constants](#constants)
- [Attributes](#attributes)
- [Class Methods](#class-methods)
  - [check](#check)
  - [act_as_shopify_organization](#act_as_shopify_organization)
  - [acting_as_shopify_organization?](#acting_as_shopify_organization)
  - [reset](#reset)
- [Instance Methods](#instance-methods)
  - [shopifolk?](#shopifolk)

## Constants
- `GCLOUD_CONFIG_FILE` 
- `DEV_PATH` 
- `SECTION` 
- `FEATURE_NAME` 

## Attributes
- `acting_as_shopify_organization` 

## Class Methods

### check
`check()`
will return if the user appears to be a Shopify employee, based on several
heuristics

#### Returns

*   `is_shopifolk` - returns true if the user is a Shopify Employee


#### Example

    ShopifyCli::Shopifolk.check

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/shopifolk.rb, line 27
def check
  return false unless ShopifyCli::Config.get_bool(&#39;shopifolk-beta&#39;, &#39;enabled&#39;)

  ShopifyCli::Shopifolk.new.shopifolk?
end
```
</p></details>

---

### act_as_shopify_organization
`act_as_shopify_organization()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/shopifolk.rb, line 33
def act_as_shopify_organization
  @acting_as_shopify_organization = true
end
```
</p></details>

---

### acting_as_shopify_organization?
`acting_as_shopify_organization?()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/shopifolk.rb, line 37
def acting_as_shopify_organization?
  !!@acting_as_shopify_organization || (Project.has_current? &amp;&amp; Project.current.config[&#39;shopify_organization&#39;])
end
```
</p></details>

---

### reset
`reset()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/shopifolk.rb, line 41
def reset
  @acting_as_shopify_organization = nil
end
```
</p></details>

---

## Instance Methods

### shopifolk?
`shopifolk?()`
will return if the user is a Shopify employee

#### Returns

*   `is_shopifolk` - returns true if the user has `dev` installed and

a valid google cloud config file with email ending in "@shopify.com"

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/shopifolk.rb, line 54
def shopifolk?
  return false unless ShopifyCli::Config.get_bool(&#39;shopifolk-beta&#39;, &#39;enabled&#39;)
  return true if Feature.enabled?(FEATURE_NAME)

  if shopifolk_by_gcloud? &amp;&amp; shopifolk_by_dev?
    ShopifyCli::Feature.enable(FEATURE_NAME)
    true
  else
    ShopifyCli::Feature.disable(FEATURE_NAME)
    false
  end
end
```
</p></details>

---
