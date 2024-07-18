Link to Arxiv paper: https://arxiv.org/pdf/2308.06818

**Setup:**

We have a swing (arm) with length l=1, and a sphere (human) attached of mass m=1. The human contracting and extending is modeled by changing the length of the arm by  $l_{\pm} = \pm \frac{\Delta l}{2}$. 

**Control:** In the paper, they set the control to be the rate of change of the $l$, $u = \dot{l}$. This is equivalent to the rate of change of the position of the sphere along the axis of the arm, since this changes the effective length of the pendulum. Since Mujoco works with force controls, we have to train the RL to find the optimal force to apply to the sphere along the axis of the arm, and then convert this back to an optimal speed $\dot{l}$. This involves subtracting $mg\cos \theta$ from the acceleration (since Mujoco will be fighting gravity) and then integrating to get the velocity. Equivalently, we could simply read out the velocities from data.qvel[1]. 

**Goal:** We want to find the control $u(t)$ that maximizes the angle $\theta$ between the vertical and the arm in the minimum time, subject to some basic constraints (basically we don't want the human to change his height unrealistically fast, we can deal w these later).  

In Mujoco, it is difficult to directly edit the length of the arm. Instead, since the arm is massless anyway, we edit the position of the sphere along the arm. If $\Delta l$ is the total maximum length change of the arm (ie the length of the human), then the maximum extension of the sphere up and down the arm is $\pm \frac{\Delta l}{2}$.

**Degrees of freedom** $(\theta, q, \dot{\theta}, \dot{q})$

Explanation: $\theta$ is the angle between the arm and the vertical, 0 when the arm is hanging down. $q$ is the position of the sphere along the arm, centered at $l + \Delta l$.



**RL:**

We want to maximize the **maximum** angle the swing reaches. This is not a running cost because the swing needs to sweep through different angles to get higher, so it makes no sense to penalize small angles all the time. Its also not exactly a terminal cost because we don't care what the final angle is, we care what the maximum angle the swing achieved is (the swing could end up at $\theta = 0$ after having done a full loop, that would be a success). I think the best way to do it is to record the max angle and add it to the reward function

pseudocode: 

`max angle = starting angle`

`for every step:`

`theta = data.qpos[0]`

`if theta > max angle:`

`max angle = theta`

`cost += (2pi - max angle)**2`





