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
 ## Introduction of  Curriculum Learning (CL), within the aspects of Reinforcement learning. ​
- What is CL?
CL involves designing a curriculum (which can be something as simple as a sequence of subtasks) for the RL agent, which improves it’s learning
CL has shown to expedite the speed of convergence, but it may or may not affect the final performance[1]
Curriculum Learning → Automatic Curriculum Learning​

Designing a curricula can be cumbersome and non-intuitive in certain scenarios; Manual Curriculum design is not always an option
We try to automate this process by employing Automatic Curriculum Learning in existing Reinforcement Learning algorithms
Idea is to design a teacher agent that looks at the performance of the student agent (RL agent here) and provides it with a curricula (set of tasks or subtasks ) that can improve its learning

- Not that straightforward
Teacher agent is supposed to be all-knowing such that it can design a curricula that improves student’s perf.
But teacher also learns along with the student during an environment
Thus, concurrent learning of student and teacher agent takes place in tandem
## INTUITION BEHIND CL
- The idea of Curriculum learning is to break problem into incremental stages of smaller/easier problems to essentially solve the problem in “steps”

- Idea sounds familiar?
Reinforcement learning algorithms are based on incremental rewards that are given for choosing the right action in any given an action-state pair.​

- Curriculum learning involves breaking those rewards to maximize the reward gain.

- We use Teacher-Student Curriculum Learning (TSCL) Model​

- Teacher-Guided Curriculum​
The student is the RL agent handling the actual task,
the teacher agent designs the strategy for selecting the task.
The student's goal is to master a complex task that may be difficult to learn directly.
To make this task easier to learn, teacher agents guide students through the training process by selecting appropriate subtasks 

# Proposed Method: Automatic Curriculum Learning 

- ACL algorithm that we propose here has two agents: student agent, and the teacher agent

Student agent:
RL agent which run the desired task/plays the game
Teacher agent:
tells student how it performed on the current task
then based on some heuristics, it instructs the student agent on what task to perform next such that it’s learning will could be sped up

How the student performed on the instructed task/subtask is used to improve the teacher model

The improved teacher model then provides the student agent with the appropriate reinforcement/punishment such that student can improve


- Algorithm steps:
1. We’ll call the output of the teacher agent as improvement
2. improvement basically measures the direction that the student agent is taking
3. Embedded in it is the measure of quality of the action taken by the student
4. improvement is then used to calculate the reinforcement signal for the student agent
5. This reinforcement signal helps student agent learn what task to perform next
6. Taking this as the target, student agent’s learning is improved!



