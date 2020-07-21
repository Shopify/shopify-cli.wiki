Implementing a new project type
-------------------------------

Implementing a new project type is easy.

First create a new folder `lib/project_types/<type name>`. This type name will setup how your project is loaded. For instance if you name your folder `foo`, it can be loaded by calling `ProjectType.load_type(:foo)`. Inside your new project type create a cli.rb file with the following contents. (`Foo` can be replaced by your own namespace)

```ruby
# frozen_string_literal: true
module Foo
  class Project < ShopifyCli::ProjectType
    # hidden_feature will hide this type from the create command so that users
    # wont discover it while you are developing it.
    hidden_feature
    # hidden_feature(feature_set: :foo_project) can be used to conditionally show this project type

    # creator defines the class to be loaded to create your app along with a title for it
    creator 'Foo App', 'Foo::Commands::Create'

    # register_command is used to define other commands on your project type.
    # This means providing the class to call, along with its calling name `shopify build`
    # register_command('Foo::Commands::Build', "build")
  end

  # define/autoload project specific Commands
  # We leverage autoload so that we do not require all of our source code at startup.
  # if we required all of our files at startup, the cli would be slow
  module Commands
    # Project.project_filepath is used so that your filepaths will not break if
    # our setup changes. It defines the filepath, relative to your project type.
    autoload :Create, Project.project_filepath('commands/create')
    # autoload :Build, Project.project_filepath('commands/build')
  end

  # define/autoload project-specific Tasks
  module Tasks
  end

  # define/autoload project-specific Forms
  module Forms
  end

  # define/autoload project specific service objects
  autoload :FooBulder, Project.project_filepath('foo_builder')
end
```

Now you have defined a new project type. We need to define how your project can be created. As you can see in the above code snippet we have declared `creator 'Foo App', 'Foo::Commands::Create'` This means that when the user is selecting what they want to build, they will be prompted with `Foo App` and the class `Foo::Commands::Create` will be called when that project has been selected. We have also specified in the Commands module that we autoload the `Foo::Commands::Create` class from the `Project.project_filepath('commands/create')`. This means it will autoload from `lib/project_types/foo/commands/create.rb` So lets implement that.

```ruby
# lib/project_types/foo/commands/create.rb
module Foo
  module Commands
    class Create < ShopifyCli::SubCommand
      def call(args, name)
        project_name = 'new_proj'
        @ctx.mkdir_p(project_name) # create the new directory
        @ctx.root = File.join(@ctx.root, project_name) # change our context to the new directory
        @ctx.write('index.html', '<body><h1>Hello World</h1></body>') # create a new file
        # write the .shopify-app-cli file with the foo app type
        # this will indicate that your project type `foo` should be loaded when in this directory
        ShopifyCli::Project.write(@ctx, 'foo')
      end

      def self.help
        <<~HELP
        {{command:#{ShopifyCli::TOOL_NAME} create foo}}: Creates a foo project.
          Usage: {{command:#{ShopifyCli::TOOL_NAME} create foo}}
        HELP
      end
    end
  end
end
```

So now we have a creator class ready, if you have your development instance loaded in your console, you should be able to run `shopify create foo`. That will create a new directory with an index.html file inside of it as well as a `.shopify-app-cli` file, indicating the project type.

If you want to see your project listed in the `shopify create` command then you can delete the `hidden_feature` line from `Foo::Project`.

To see more about `hidden_feature` please see the [feature sets page](https://github.com/Shopify/shopify-app-cli/wiki/Feature-Sets#hidden_feature)