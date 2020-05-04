Developing Shopify App CLI often requires having multiple instances of the tool installed for testing purposes. There are two commands that give developers greater control over their Shopify App CLI environment:

### Load a development instance

```console
# Change to a directory where you want your instance
$ cd /path/to/instance

# Clone the repo for development purposes
$ git clone git@github.com:Shopify/shopify-app-cli.git

# Configure the CLI to use your development instance
$ shopify load-dev /path/to/instance/shopify-app-cli
```

The `load-dev` command loads the version of Shopify App CLI that you cloned into `/path/to/instance/shopify-app-cli`.

### Reload the production instance

```console
$ shopify load-system
```

The `load-system` command resets the CLI to use the production instance.

### Using a local copy of Partners Dashboard

The local partners dashboard can be used but you will need to run identity and partners, and make sure that it has an account setup on it. Then you can run Shopify commands prefixed with `SHOPIFY_APP_CLI_LOCAL_PARTNERS=1` to switch the API calls to be local.

```console
$ SHOPIFY_APP_CLI_LOCAL_PARTNERS=1 shopify create
```

### VM testing

A Vagrantfile is provided with some images for testing cross-platform. For more information see the [Vagrant docs](https://www.vagrantup.com/docs/). Here's how to test the install script on Ubuntu.

```
$ vagrant up ubuntu
$ vagrant ssh ubuntu
vagrant$ cd /vagrant
vagrant$ eval "$(cat install.sh)"
```

### Ruby console

You can run `rake console` inside this repo to interact with the CLI's ruby API inside of an `irb` console.

```
rake console
irb(main):001:0> ShopifyCli::ROOT
=> "/Users/me/src/github.com/Shopify/shopify-cli"
```
