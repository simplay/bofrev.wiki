Lets say you plan do write your own bofrev application, lets call it _myfoobargame_, then you will have to perform at least the following initial steps (note to myself - how about implementing a neat generator that allows to generate a basic running bofrev app?): 
1. clone bofrev
2. create a new sub directory in src/apps/ called myfoobargame
3. cd into src/apps/myfoobargame
4. create a new ruby file called myfoobargame_meta_data that looks like the following
```ruby
require 'game_meta_data'
class MyfoobargameMetaData
 extends GameMetaData
...
```

5. define all abstract methods in MyfoobargameMetaData extended by GameMetaData. Please have a look at the docs in GameMetaData.