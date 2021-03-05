ShopifyCli::Git wraps git functionality to make it easier to integrate will
git.

- [Class Methods](#class-methods)
  - [sha](#sha)
  - [clone](#clone)
  - [branches](#branches)
  - [init](#init)

## Class Methods

### sha
`sha(dir: Dir.pwd, ctx: Context.new)`
will return the current sha of the cli repo

#### Parameters

*   `dir` - the directory of the git repo. This defaults to the cli repo
*   `ctx` - the current running context of your command


#### Returns

*   `sha_string` - string of the sha of the most recent commit to the repo


#### Example

    ShopifyCli::Git.sha

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/git.rb, line 23
def sha(dir: Dir.pwd, ctx: Context.new)
  rev_parse(&quot;HEAD&quot;, dir: dir, ctx: ctx)
end
```
</p></details>

---

### clone
`clone(repository, dest, ctx: Context.new)`
will make calls to git to clone a new repo into a supplied destination, it
will also output progress of the cloning process.

#### Parameters

*   `repository` - a git url for git to clone the repo from
*   `dest` - a filepath to where the repo should be cloned to
*   `ctx` - the current running context of your command, defaults to a new
    context.


#### Returns

*   `sha_string` - string of the sha of the most recent commit to the repo


#### Example

    ShopifyCli::Git.clone('git@github.com:shopify/test.git', 'test-app')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/git.rb, line 45
def clone(repository, dest, ctx: Context.new)
  if Dir.exist?(dest)
    ctx.abort(ctx.message(&quot;core.git.error.directory_exists&quot;))
  else
    success_message = ctx.message(&quot;core.git.cloned&quot;, dest)
    CLI::UI::Frame.open(ctx.message(&quot;core.git.cloning&quot;, repository, dest), success_text: success_message) do
      clone_progress(&quot;clone&quot;, &quot;--single-branch&quot;, repository, dest, ctx: ctx)
    end
  end
end
```
</p></details>

---

### branches
`branches(ctx)`
will fetch the repos list of branches.

#### Parameters

*   `ctx` - the current running context of your command, defaults to a new
    context.


#### Returns

*   `branches` - [String] an array of strings that are branch names


#### Example

    branches = ShopifyCli::Git.branches(@ctx)

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/git.rb, line 71
def branches(ctx)
  output, status = ctx.capture2e(&quot;git&quot;, &quot;branch&quot;, &quot;--list&quot;, &quot;--format=%(refname:short)&quot;)
  ctx.abort(ctx.message(&quot;core.git.error.no_branches_found&quot;)) unless status.success?

  branches = if output == &quot;&quot;
    [&quot;master&quot;]
  else
    output.split(&quot;\n&quot;)
  end

  branches
end
```
</p></details>

---

### init
`init(ctx)`
will initialize a new repo in the current directory. This will output if it
was successful or not.

#### Parameters

*   `ctx` - the current running context of your command, defaults to a new
    context.


#### Example

    ShopifyCli::Git.init(@ctx)

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/git.rb, line 96
def init(ctx)
  output, status = ctx.capture2e(&quot;git&quot;, &quot;status&quot;)

  unless status.success?
    ctx.abort(ctx.message(&quot;core.git.error.repo_not_initiated&quot;))
  end

  if output.include?(&quot;No commits yet&quot;)
    ctx.abort(ctx.message(&quot;core.git.error.no_commits_made&quot;))
  end
end
```
</p></details>

---
