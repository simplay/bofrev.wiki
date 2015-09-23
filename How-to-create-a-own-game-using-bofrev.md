In the following an explanation how to create your own bofrev application. Please note that bofrev is still heavely under development and thus its "API" may change a lot. However, I try to keep this _howto_ up to date.

**INFO**: This how-to is partially outdated. Instead putting an own game into `src/apps/` put it into `demos/`. I will update this article soon.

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

+ First, define the method `process_event` that defines how user inputs should be processed. In other words, this method defines what should happen when a user presses some keyboard button, moves or drags his mouse over the canvas. The idea is to implement a handle that reacts to certain user input events, and then, define how those events should be handled and also how the game state should be updated accordingly. 

```ruby
  def process_event(message)
    # my fancy event processing implementation
  end
```

the input argument message is an object of type Event, containing the name of the received user input and its content. Please have a look at the documentation of class Event and/or have a look at other bofrev apps.

+ Next, define the method `process_ticker` that defines how your game should be updated over time. More precisely, a so called ticker thread uses this method definition to periodically update the game accordingly. 

a ticker thread (defining the world clock) should update the game. 

```ruby
  def process_ticker
    # my fancy ticker event processing implementation
  end
```

by inheriting from class Map, your map class has access to some special data structures, such as:
+ `@sound_effect` containing all predefined sounds that can be played (according to your meta_data class)
 + e.g. `@sound_effect.play(:foobarization)` to call the sound that maps to the key `:foobarization` in `sound_effect_list` in your MyfoobargameMetaData class.
+ @grid the game grid filled with GameField instances. Have a look at their class docs. 
 + usage example: draw onto the grid at a certain location: `@grid.field_at(idx, row_idx+1).color = Color.green`
+ `@prev_iter_grid` the grid state from the previous iteration
+ `@shape_manager` to detect collisions between Shape instances.
+ `@layer_manager` to draw Shape instances at different levels.
+ `initiate_game_over` to finish the game.
+ ...

10. Modify the method `derive_game_model` and extend it by your case statement (this will soon be refactored, tho). 
```ruby
# add this new path
require_relative 'apps/myfoobargame/myfoobargame_meta_data'

class GameSettings
  # modify this method and extend it by a new case to load your meta_data
  def derive_game_model
    case @selected_game
    when 1
      TetrisMetaData
    when 2
      GameOfLifeMetaData
    when 3
      SokobanMetaData
    when 4
      SnakeMetaData
    when 5
      PingPongMetaData
    when 6
      FractalMetaData
    when 7
      DemoSpritesMetaData
    when 8
      MyfoobargameMetaData
    end
  end

``` 

You should be able to start you game by entering `ruby bofrev -g 8` in your console. Congrats, you made it! :+1: 
