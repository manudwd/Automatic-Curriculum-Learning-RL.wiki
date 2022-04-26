Welcome to the Automatic-Curriculum-Learning-RL wiki!

# Reinforcement - Learning

Reinforcement learning involves an agent, a set of states $S$, and a set $A$ of actions per state. By performing an action $a ∈ A$, the agent transitions from state to state. Executing an action in a specific state provides the agent with a reward (a numerical score).

The goal of the agent is to maximize its total reward. It does this by adding the maximum reward attainable from future states to the reward for achieving its current state, effectively influencing the current action by the potential future reward. This potential reward is a weighted sum of expected values of the rewards of all future steps starting from the current state. 

# Environment Descriptions

# BipedalWalker-v3

Reward is given for moving forward, total 300+ points up to the far end. If the robot falls, it gets -100. Applying motor torque costs a small amount of points, more optimal agent will get better score. State consists of hull angle speed, angular velocity, horizontal speed, vertical speed, position of joints and joints angular speed, legs contact with ground, and 10 lidar rangefinder measurements. There's no coordinates in the state vector.

![image](https://user-images.githubusercontent.com/56117150/165374707-b5576286-9f9a-4b2c-a337-ef39804ae8a8.png)


Source: https://github.com/openai/gym/blob/master/gym/envs/box2d/bipedal_walker.py


# Taxi-v3

![image](https://user-images.githubusercontent.com/56117150/165374773-55495068-dad5-4ba5-9e39-33b0f232e395.png)


This task was introduced in to illustrate some issues in hierarchical reinforcement learning. There are 4 locations (labeled by different letters) and your job is to pick up the passenger at one location and drop him off in another. You receive +20 points for a successful dropoff, and lose 1 point for every timestep it takes. There is also a 10 point penalty for illegal pick-up and drop-off actions.

# MountainCar-v0

A car is on a one-dimensional track, positioned between two "mountains". The goal is to drive up the mountain on the right; however, the car's engine is not strong enough to scale the mountain in a single pass. Therefore, the only way to succeed is to drive back and forth to build up momentum.

![image](https://user-images.githubusercontent.com/56117150/165374847-0ff6c9ed-95ac-4c07-af40-b6e5f4a57d9f.png)

Source: https://github.com/openai/gym/blob/master/gym/envs/classic_control/mountain_car.py

# CartPole-v0-v1

- A pole is attached by an un-actuated joint to a cart, which moves along a frictionless track.


- Pendulum starts upright, goal is to prevent it from falling over by controlling the cart's velocity.

![image](https://user-images.githubusercontent.com/56117150/165375011-8672abf9-138b-4212-8740-44a070147c34.png)

**Environment variables:** 

**Observation**

    ### Action Space
    The action is a `ndarray` with shape `(1,)` which can take values `{0, 1}` indicating the direction of the fixed force the cart is pushed with.
    | Num | Action                 |
    |-----|------------------------|
    | 0   | Push cart to the left  |
    | 1   | Push cart to the right |

    ### Observation Space
    The observation is a `ndarray` with shape `(4,)` with the values corresponding to the following positions and velocities:
    | Num | Observation           | Min                  | Max                |
    |-----|-----------------------|----------------------|--------------------|
    | 0   | Cart Position         | -4.8                 | 4.8                |
    | 1   | Cart Velocity         | -Inf                 | Inf                |
    | 2   | Pole Angle            | ~ -0.418 rad (-24°)  | ~ 0.418 rad (24°)  |
    | 3   | Pole Angular Velocity | -Inf                 | Inf                |


**Reward**: +1 for every step taken​

Starting state: All observations are assigned a uniform​
random value between ±0.05​

**Episode Termination:**

Pole Angle is more than 12 degree

Cart Position is more than 24

Episode length is greater than 500

Source: https://github.com/openai/gym/blob/master/gym/envs/classic_control/cartpole.py


# PROJECT IDEA

![image](https://user-images.githubusercontent.com/56117150/165375611-ca2fb335-636a-4bb1-8825-a08a1860afe3.png)
