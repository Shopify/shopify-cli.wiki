class ShopifyCli::Git
========================

- [Constants](#constants)
- [Class Methods](#class-methods)
  - [new](#new)
  - [exec](#exec)
  - [sha](#sha)
  - [clone](#clone)
- [Instance Methods](#instance-methods)
  - [branches](#branches)
  - [init](#init)

# Constants
- `GIT_SHA_PATTERN` 
- `PROJECT_EXISTS` 

# Class Methods

---
### new
`new(ctx)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/git.rb, line 6
def initialize(ctx)
  @ctx = ctx
end
```
</p></details>

---
### exec
`exec(*args, dir: Dir.pwd, default: nil, ctx: Context.new)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/git.rb, line 37
def exec(*args, dir: Dir.pwd, default: nil, ctx: Context.new)
  args = %w(git) + args
  out, _, stat = ctx.capture3(*args, chdir: dir)
  return default unless stat.success?
  out.chomp
end
```
</p></details>

---
### sha
`sha(dir: Dir.pwd, ctx: Context.new)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/git.rb, line 44
def sha(dir: Dir.pwd, ctx: Context.new)
  rev_parse(&#39;HEAD&#39;, dir: dir, ctx: ctx)
end
```
</p></details>

---
### clone
`clone(repository, dest, ctx: Context.new)`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/git.rb, line 48
def clone(repository, dest, ctx: Context.new)
  if Dir.exist?(dest)
    ctx.abort(PROJECT_EXISTS)
  else
    CLI::UI::Frame.open(&quot;Cloning into #{dest}...&quot;) do
      clone_progress(&#39;clone&#39;, &#39;--single-branch&#39;, repository, dest, ctx: ctx)
    end
    ctx.done(&quot;Cloned app in #{dest}&quot;)
  end
end
```
</p></details>

# Instance Methods

---
### branches
`branches()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/git.rb, line 10
def branches
  output, status = @ctx.capture2e(&#39;git&#39;, &#39;branch&#39;, &#39;--list&#39;, &#39;--format=%(refname:short)&#39;)
  @ctx.abort(&quot;Could not find any git branches&quot;) unless status.success?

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
`init()`

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/git.rb, line 23
def init
  output, status = @ctx.capture2e(&#39;git&#39;, &#39;status&#39;)

  unless status.success?
    msg = &quot;Git repo is not initiated. Please run `git init` and make at least one commit.&quot;
    @ctx.abort(msg)
  end

  if output.include?(&#39;No commits yet&#39;)
    @ctx.abort(&quot;No git commits have been made. Please make at least one commit.&quot;)
  end
end
```
</p></details>
