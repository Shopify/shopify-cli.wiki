class ShopifyCli::AdminAPI
========================

- [Class Methods](#class-methods)
  - [query](#query)

# Class Methods

---
### query
`query(ctx, body, api_version: nil, shop: nil, **variables)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/admin_api.rb, line 9
def query(ctx, body, api_version: nil, shop: nil, **variables)
  @shop = shop
  authenticated_req(ctx) do
    api_client(ctx, api_version).query(body, variables: variables)
  end
end
```
</p></details>
