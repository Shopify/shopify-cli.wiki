Developing Shopify App CLI often requires having multiple instances of the tool installed for testing purposes.
Developers can clone the repository to set up a testing environment:

```console
# Change to a directory where you want your instance
$ cd /path/to/instance

# Clone the repo for development purposes
$ git clone git@github.com:Shopify/shopify-app-cli.git
```

And run the local version of the Shopify App CLI:

```console
# Run the local version by running the CLI binary directly
$ cd shopify-app-cli
$ ./bin/shopify help
```

To make running the development version of the CLI easier, you can add an alias for it to your shell profile, for 
example:

```console
alias shopify-dev='/path/to/instance/shopify-app-cli/bin/shopify'
```

### Using a local copy of Partners Dashboard

The local partners dashboard can be used but you will need to run identity and partners, and make sure that it has an account setup on it. Then you can run Shopify commands prefixed with `SHOPIFY_APP_CLI_LOCAL_PARTNERS=1` to switch the API calls to be local.

```console
$ SHOPIFY_APP_CLI_LOCAL_PARTNERS=1 shopify create
```

### Ruby console

You can run `rake console` inside this repo to interact with the CLI's ruby API inside of an `irb` console.

```
rake console
irb(main):001:0> ShopifyCli::ROOT
=> "/Users/me/src/github.com/Shopify/shopify-cli"
```
