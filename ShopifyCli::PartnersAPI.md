class ShopifyCli::PartnersAPI
========================

- [Constants](#constants)
- [Class Methods](#class-methods)
  - [id](#id)
  - [cli_id](#cli_id)
  - [auth_endpoint](#auth_endpoint)
  - [endpoint](#endpoint)
  - [query](#query)
- [Instance Methods](#instance-methods)
  - [auth_headers](#auth_headers)

# Constants
- `ENV_VAR` 
- `AUTH_PROD_URI` 
- `AUTH_DEV_URI` 
- `PROD_URI` 
- `DEV_URI` 
- `PROD_ID` 
- `DEV_ID` 
- `PROD_CLI_ID` 
- `DEV_CLI_ID` 

# Class Methods

---
### id
`id()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/partners_api.rb, line 16
def id
  ENV[ENV_VAR].nil? ? PROD_ID : DEV_ID
end
```
</p></details>

---
### cli_id
`cli_id()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/partners_api.rb, line 20
def cli_id
  ENV[ENV_VAR].nil? ? PROD_CLI_ID : DEV_CLI_ID
end
```
</p></details>

---
### auth_endpoint
`auth_endpoint()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/partners_api.rb, line 24
def auth_endpoint
  ENV[ENV_VAR].nil? ? AUTH_PROD_URI : AUTH_DEV_URI
end
```
</p></details>

---
### endpoint
`endpoint()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/partners_api.rb, line 28
def endpoint
  ENV[ENV_VAR].nil? ? PROD_URI : DEV_URI
end
```
</p></details>

---
### query
`query(ctx, body, **variables)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/partners_api.rb, line 32
def query(ctx, body, **variables)
  authenticated_req(ctx) do
    api_client(ctx).query(body, variables: variables)
  end
end
```
</p></details>

# Instance Methods

---
### auth_headers
`auth_headers(token)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/partners_api.rb, line 58
def auth_headers(token)
  { Authorization: &quot;Bearer #{token}&quot; }
end
```
</p></details>
