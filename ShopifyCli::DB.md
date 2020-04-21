class ShopifyCli::DB
========================
Persists transient data like access tokens that may be cleared when user
clears their session

All of the instance methods documented here can be used as class methods. All
class methods are forwarded to a new instance of the database, pointing at the
default path.

- [Instance Methods](#instance-methods)
  - [keys()](#keys)
  - [exists?(key)](#exists)
  - [set(**args)](#set)
  - [get(key) { || ... }](#get)
  - [del(*args)](#del)
  - [clear()](#clear)
- [Extends](#extends)

# Instance Methods

---
### keys
`keys()`
Get all keys that exist in the database.

#### Returns
*   `keys`: an array of symbols or keys that exist in the database


#### Usage

    ShopifyCli::DB.keys

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/db.rb, line 30
def keys
  db.transaction(true) { db.roots }
end
```
</p></details>

---
### exists?
`exists?(key)`
Check to see if a key exists in the database, the key will only exist if it
has a value so if the key exists then there is also a value.

#### Parameters
*   `key`: a string or a symbol representation of a key that is stored in the
    DB


#### Returns
*   `exists`: a boolean value if the key exists in the database


#### Usage

    exists = ShopifyCli::DB.exists?('admin_access_token')

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/db.rb, line 47
def exists?(key)
  db.transaction(true) { db.root?(key) }
end
```
</p></details>

---
### set
`set(**args)`
Persist a value by key in the local storage

#### Parameters
*   `**args`: a hash of keys and values to persist in the database


#### Usage

    ShopifyCli::DB.set(admin_access_token: 'token', metric_consent: true)

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/db.rb, line 60
def set(**args)
  db.transaction do
    args.each do |key, val|
      if val.nil?
        db.delete(key)
      else
        db[key] = val
      end
    end
  end
end
```
</p></details>

---
### get
`get(key) { || ... }`
Gets a value from the DB that is associated with the supplied key

#### Parameters
*   `key`: a string or a symbol representation of a key that is stored in the
    DB


#### Returns
*   `value`: will be the previously saved value or nil if the key does not
    exist in the database.


#### Usage

    ShopifyCli::DB.get(:admin_access_token)

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/db.rb, line 85
def get(key)
  val = db.transaction(true) { db[key] }
  val = yield if val.nil? &amp;&amp; block_given?
  val
end
```
</p></details>

---
### del
`del(*args)`
Deletes a value from the local storage

#### Parameters
*   `*args`: an array of strings or symbols that are keys to be removed from
    the database


#### Usage

    ShopifyCli::DB.del(:admin_access_token)

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/db.rb, line 100
def del(*args)
  db.transaction { args.each { |key| db.delete(key) } }
end
```
</p></details>

---
### clear
`clear()`
Drops all keys from the database.

#### Usage

    ShopifyCli::DB.clear

<details><summary>see source</summary><p>

```ruby
# File lib/shopify-cli/db.rb, line 110
def clear
  del(*keys)
end
```
</p></details>

# Extends

- SingleForwardable
