## New

* Discrete platformer environment following `gym` environment standards

```python
def DiscretePlatformerEnv(gym.Env):
    def __init__(self):
        ...
    def seed(self):
        ...
    def step(self):
        """ Updates the environment state """
        ...
    def reset(self):
        """ Sets the state of the environment """
        ...
    def render(self):
        """ Displays a graphical view of the environment """
        ...
    def close(self):
        """ Closes the graphical window """
        ...
```
#### `DiscretePlatformer` class

##### Observation

1. Player horizontal position (value in `[0..209]`)
2. Map end point horizontal position (value in `[0..200]`)

##### Actions

1. Move the player to the left
2. Move the player to the right

##### Reward

* Reach map end point: `+10.0`
* Move towards map end point: `+1.0`
* Move away map end point: `-2.0`
* Leave map: `-10.0`

##### Starting state (default)

* Player horizontal position is randomly setted up to a value in `[10..90]U[110..190]`
* Map end point horizontal position is setted up to `100`

##### Episode Termination

* Player horizontal position not between `[0..209]`
* Map end point reached by the player

##### Physics

* Horizontal speed: `10 pixels/loop`

## Updates

#### `Platformer` class

##### Observation

1. Player horizontal position (value in `[0..209]`)
2. Player horizontal velocity (value in `[-10..10]`) 
3. Map end point horizontal position (value in `[0..200]`)

##### Reward

*Note: This part will be updated in the next release according to the results provided by reinforcement learning tests with a Deep Q-network.* 

* Reach map end point: `+10.0`
* Move towards map end point: `+1.0`
* Stay in place: `-2.0`
* Move away map end point: `-2.0`
* Leave map: `-10.0`

##### Starting state (default)

* Player horizontal position is randomly setted up to a value in `[10..90]U[110..190]`
* Map end point horizontal position is setted up to `100`

##### Episode termination:

* Player position not between `[0..209]`