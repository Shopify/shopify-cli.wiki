ShopifyCli::PartnersAPI provides easy access to the partners dashboard CLI
schema.

- [Constants](#constants)
- [Class Methods](#class-methods)
  - [query](#query)
  - [partners_url_for](#partners_url_for)
- [Instance Methods](#instance-methods)
  - [auth_headers](#auth_headers)

## Constants
- `LOCAL_DEBUG` Defines the environment variable that this API looks for to operate on local
services. If you set this environment variable in your shell then the partners
API will operate on your local instance

#### Example

    SHOPIFY_APP_CLI_LOCAL_PARTNERS=1 shopify create


## Class Methods

### query
`query(ctx, query_name, **variables)`
issues a graphql query or mutation to the Shopify Partners Dashboard CLI
Schema. It loads a graphql query from a file so that you do not need to use
large unwieldy query strings. It also handles authentication for you as well.

#### Parameters
*   `ctx`: running context from your command
*   `query_name`: name of the query you want to use, loaded from the
    `lib/graphql` directory.
*   `**variables`: a hash of variables to be supplied to the query or mutation


#### Raises

*   http 404 will raise a ShopifyCli::API::APIRequestNotFoundError
*   http 400..499 will raise a ShopifyCli::API::APIRequestClientError
*   http 500..599 will raise a ShopifyCli::API::APIRequestServerError
*   All other codes will raise ShopifyCli::API::APIRequestUnexpectedError


#### Returns

*   `resp` - graphql response data hash. This can be a different shape for
    every query.


#### Example

    ShopifyCli::PartnersAPI.query(@ctx, 'all_organizations')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/partners_api.rb, line 47
def query(ctx, query_name, **variables)
  CLI::Kit::Util.begin do
    api_client(ctx).query(query_name, variables: variables)
  end.retry_after(API::APIRequestUnauthorizedError, retries: 1) do
    ShopifyCli::IdentityAuth.new(ctx: ctx).reauthenticate
  end
rescue API::APIRequestUnauthorizedError =&gt; e
  if (request_info = auth_failure_info(ctx, e))
    ctx.puts(ctx.message(&quot;core.api.error.failed_auth_debugging&quot;, request_info))
  end
  ctx.abort(ctx.message(&quot;core.api.error.failed_auth&quot;))
rescue API::APIRequestNotFoundError
  ctx.puts(ctx.message(&quot;core.partners_api.error.account_not_found&quot;, ShopifyCli::TOOL_NAME))
end
```
</p></details>

---

### partners_url_for
`partners_url_for(organization_id, api_client_id, local_debug)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/partners_api.rb, line 62
def partners_url_for(organization_id, api_client_id, local_debug)
  if ShopifyCli::Shopifolk.acting_as_shopify_organization?
    organization_id = &quot;internal&quot;
  end
  &quot;#{partners_endpoint(local_debug)}/#{organization_id}/apps/#{api_client_id}&quot;
end
```
</p></details>

---

## Instance Methods

### auth_headers
`auth_headers(token)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/partners_api.rb, line 112
def auth_headers(token)
  { Authorization: &quot;Bearer #{token}&quot; }
end
```
</p></details>

---
