### New

* `gym_platformer` package
```sh
git clone https://github.com/Aydens01/gym-platformer.git
cd gym-platformer
pip install -e .
```
* Platformer environment following `gym` environment standards

```python
def PlatformerEnv(gym.Env):
    def __init__(self):
        ...
    def seed(self):
        ...
    def step(self):
        """ Updates the environment state """
        ...
    def reset(self):
        """ Sets the state of the environment randomly """
        ...
    def render(self):
        """ Displays a graphical view of the environment """
        ...
    def close(self):
        """ Closes the graphical window """
        ...
```

#### `Platformer` class

##### Observation

1. Player horizontal position (value in `[0..720]`)
2. Player horizontal velocity (value in `[-inf..inf]`)
3. End point horizontal position (value in `[0..720]`)

##### Actions

1. Move the player to the left
2. Move the player to the right

##### Reward

*Note: This part will be updated in the next release according to the results provided by reinforcement learning tests with a Deep Q-network.* 

* End point reached: `+10`
* Moving towards end point: `+1`
* Not moving at all: `+0`
* Not moving towards end point: `-1`

##### Starting state

* Player horizontal position: random value in `[180..540]`
* End point horizontal position: random value in `[32..712]`
* Player horizontal velocity: `0 pixel/loop`

##### Episode termination:

* Player position not between `[0..720]`
* End point reached by the player

##### Physics

* Horizontal acceleration: `1 pixel/loop`