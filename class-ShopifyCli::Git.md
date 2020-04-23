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
  rev_parse(&#39;HEAD&#39;, dir: dir, ctx: ctx)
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
    ctx.abort(&quot;Project directory already exists. Please create a project with a new name.&quot;)
  else
    CLI::UI::Frame.open(&quot;Cloning into #{dest}...&quot;) do
      clone_progress(&#39;clone&#39;, &#39;--single-branch&#39;, repository, dest, ctx: ctx)
    end
    ctx.done(&quot;Cloned app in #{dest}&quot;)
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
  output, status = ctx.capture2e(&#39;git&#39;, &#39;branch&#39;, &#39;--list&#39;, &#39;--format=%(refname:short)&#39;)
  ctx.abort(&quot;Could not find any git branches&quot;) unless status.success?

  branches = if output == &#39;&#39;
    [&#39;master&#39;]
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
  output, status = ctx.capture2e(&#39;git&#39;, &#39;status&#39;)

  unless status.success?
    msg = &quot;Git repo is not initiated. Please run `git init` and make at least one commit.&quot;
    ctx.abort(msg)
  end

  if output.include?(&#39;No commits yet&#39;)
    ctx.abort(&quot;No git commits have been made. Please make at least one commit.&quot;)
  end
end
```
</p></details>

---
