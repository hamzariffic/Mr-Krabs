# Mr. Krabs

A modular, crab-morphology hexapod robot for Kenyan farmland, built to weed mechanically and sense soil moisture, with a focus on terrain-adaptive locomotion on muddy ground.

**Project profile:** [Mr_Crabs_Project_Profile.pdf](Mr_Crabs_Project_Profile.pdf)

## The problem
Weeding is labour-intensive and often falls in the worst conditions: rain, hail, waterlogged fields, or late at night. Wheeled and fixed-gait machines struggle on mud.

## Approach
- Joint force/torque sensing plus IMU attitude to detect terrain failure early
- A decision layer that chooses between gait reconfiguration and morphing the foot geometry of dedicated legs
- Tool and sensing legs kept separate from locomotion legs
- Layered control: joint PID, disturbance observer, sliding mode controller, ROS2 supervision

## Status
Phase 1 (Raspberry Pi Pico): locomotion test rig in assembly with three leg servos and two passive rear wheels.

## Roadmap
1. Pico prototype: locomotion rig, sensing, terrain-failure detection
2. Autonomy: Linux single-board computer running ROS2
3. Field platform: tool limbs, cameras, swarm operation

## Open questions
- Which customers benefit first, and what will they pay per acre or per job? (Hypothesis: high-value crops on wet ground, to be validated with farmers.)
- How early can terrain failure be detected from joint force and IMU data on a Pico-class controller?

## Contact
Hamza A.K. Matea, Nairobi, Kenya, hamza.mattea@gmail.com
