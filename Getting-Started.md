Lets say you plan do write your own bofrev application, lets call it _myfoobargame_, then you will have to perform at least the following initial steps (note to myself - how about implementing a neat generator that allows to generate a basic running bofrev app?): 
1. clone bofrev
2. create a new sub directory in src/apps/ called myfoobargame
3. cd into src/apps/myfoobargame
4. create a new ruby file called myfoobargame_meta_data.rb that looks like the following:

```ruby
require 'game_meta_data'
class MyfoobargameMetaData
 extends GameMetaData
...
end
```

5. define all abstract methods in MyfoobargameMetaData extended by GameMetaData. Please have a look at the docs in GameMetaData.
6. create a new ruby file called myfoobargame_map.rb that looks like the following:
```ruby
require 'game_meta_data'
require 'map'
class MyfoobargameMap < Map
 def initialize
  super
 end
end
```
7. within this new class, MyfoobargameMap, define the following two methods:
```ruby
  def process_event(message)
    # my fancy event processing implementation
  end
```

```ruby
  def process_ticker
    # my fancy ticker event processing implementation
  end
```

