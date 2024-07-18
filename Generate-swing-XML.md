This function takes as inputs

* The length of the pendulum .
* The length the human can contract and extend
* the human's mass
* initial state

and returns the appropriate xml file



``
def gen_xml(l = 1, delta_l = 0.5, m = 1, qpos = [0.2,delta_l / 2], qvel = [0,0], save=False): 
    half_arm_length = (l + delta_l / 2) / 2
    arm_pos = 10 - half_arm_length
    sphere_pos = arm_pos - half_arm_length + delta_l / 2

    xml = f'''
    <mujoco>
    <worldbody>
        <light name="top" pos="10 10 10"/>
        <body name="pendulum" euler="0 0 -30">
            <joint name="swing" type="hinge" axis="1 -1 0" pos="0 0 10"/>
            <geom name="arm" type="cylinder" size="0.01 {half_arm_length}" rgba="1 0 0 1" pos="0 0 {arm_pos}" mass = "0.1"/> <!-- adjust position and length of cylinder -->
            <body name="sphere_holder" pos="0 0 {sphere_pos}">  <!-- adjust Position of the sphere_holder body (centerpoint of sphere) -->
                <joint name="human_slider" type="slide" axis="0 0 1" range="-{delta_l / 2} {delta_l / 2}"/>
                <geom name="sphere" type="sphere" size="0.02" rgba="0 1 0 1" pos="0 0 0" mass = "{m}"/>  <!-- adjust sphere mass -->
        </body>
        </body>
        <camera name="front" pos="0 -3 9.5" xyaxes="1 0 0 0 0 1" />
    </worldbody>



    <keyframe>
        <key name="tester" qpos="{qpos[0]} {qpos[1]}" qvel="{qvel[0]} {qvel[1]}"/> <!-- adjust initial conditions -->
    </keyframe>

    <actuator>
        <motor name="my_motor" joint="human_slider" ctrlrange = "-20 20"/>
    </actuator>
    
    </mujoco>

'''
    if qpos[1] != delta_l/2:
        print("Warning: for best performance, make sure the human is standing up -> the initial position should be qpos[1] = delta_l/2")
    if save:
        with open('/Users/adampearl/Desktop/cyr-wheel/Control/swing.xml', 'w') as file:
            file.write(xml)
    return xml

``