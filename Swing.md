Link to Arxiv paper: https://arxiv.org/pdf/2308.06818

Setup: We have a swing (arm) with length l, and a sphere (human) attached of mass m. The human contracting and extending is modeled by changing the length of the arm by  $\pm \frac{\Delta l}{2}$. Instead of controlling the force applied, we control the change in length of the arm, $u(t) = \Delta l (t)$. We want to find the control $u(t)$ that maximizes the angle $\theta$ between the vertical and the arm in the minimum time, subject to some basic constraints (basically we don't want the human to change his height unrealistically fast, we can deal w these later).  

In Mujoco, it is difficult to directly edit the length of the arm. Instead, since the arm is massless anyway, we edit the position of the sphere along the arm. If $\Delta l$ is the total maximum length change of the arm (ie the length of the human), then the maximum extension of the sphere up and down the arm is $\pm \frac{\Delta l}{2}$.

Degrees of freedom $(\theta, q, \dot{\theta}, \dot{q})$
Explanation: $\theta$ is the angle between the arm and the vertical, 0 when the arm is hanging down. $q$ is the position of the sphere along the arm, centered at $l + \Delta l$.


Code:

We edit the position $q$ by writing into ` data.qpos[1] = `.

RL:

We want to maximize the **maximum** angle the swing reaches. This is not a running cost because the swing needs to sweep through different angles to get higher, so it makes no sense to penalize small angles, but not exactly a terminal cost because we don't care what the final angle is, we care what the maximum angle the swing achieved is (the swing could end up at $\theta = 0$ after having done a full loop, that would be a success). I think the best way to do it is to record the max angle and add it to the reward function

pseudocode: 

`max angle = starting angle`

`for every step:`

`theta = data.qpos[0]`

`if theta > max angle:`

`max angle = theta`

`cost += (2pi - max angle)**2`





