# WZ Systems demos

Explore the examples in the [wz-demos repository](https://github.com/wzdynamics/wz-demos). Each demo folder can have its own HTML page, linked from this index.

## Demo folders

| Folder | Examples |
| --- | --- |
| [Vehicle dynamics](https://github.com/wzdynamics/wz-demos/tree/main/vehicle_dynamics) | [Open the HTML gallery](https://wzdynamics.github.io/wz-demos/vehicle_dynamics/) |
| [Vehicle headlight virtual assessment](https://github.com/wzdynamics/wz-demos/tree/main/headlight_vta) | [Open the HTML gallery](https://wzdynamics.github.io/wz-demos/headlight_vta/) |

### Vehicle dynamics (https://wzdynamics.github.io/wz-demos/vehicle_dynamics/)

Seven scenarios demonstrate a 7-DOF vehicle model using pedal inputs, acceleration and steering requests, and closed-loop path following. The gallery includes animations, scenario descriptions, and summary metrics.

| Input mode | Scenario |
| --- | --- |
| Pedals | [Launch and emergency braking](https://wzdynamics.github.io/wz-demos/vehicle_dynamics/#launch_brake) |
| Pedals | [Turn with throttle and braking](https://wzdynamics.github.io/wz-demos/vehicle_dynamics/#pedal_turn) |
| Acceleration and steering | [Acceleration request and sine steering](https://wzdynamics.github.io/wz-demos/vehicle_dynamics/#accel_sine_steer) |
| Curve following | [Double lane change, city](https://wzdynamics.github.io/wz-demos/vehicle_dynamics/#lane_change_city) |
| Curve following | [Double lane change, highway](https://wzdynamics.github.io/wz-demos/vehicle_dynamics/#lane_change_highway) |
| Curve following | [90-degree left corner with braking](https://wzdynamics.github.io/wz-demos/vehicle_dynamics/#corner_90) |
| Curve following | [Highway curve](https://wzdynamics.github.io/wz-demos/vehicle_dynamics/#highway_curve) |

### Headlight virtual test assessment (https://wzdynamics.github.io/wz-demos/headlight_vta/)

The Headlight Regulation Package puts dynamic night-driving tests at the center of headlamp assessment. It simulates low and high beams on straights and bends to measure lane-edge visibility and assess oncoming glare, with static light-output checks screening selected regulatory requirements. Sensitivity tests show how changes such as a small shift in beam aim affect the margin to a test limit, while reliability tests verify that repeated runs with the same design produce consistent results. In the demo, a small aim change reduced right-edge visibility from 84.6 m to 79.1 m, and two runs with the same design matched across all ten IIHS conditions. Teams can use these results to spot fragile designs and prioritize physical testing before design freeze.


## Contact

Email: [wz.team@outlook.com](mailto:wz.team@outlook.com)

## Adding a demo folder

Add the folder and its HTML page to the repository, then add a row to the table above with links to the folder and its published page. GitHub Pages publishes the repository's `main` branch from the root; the page URL follows `https://wzdynamics.github.io/wz-demos/<folder>/` when the folder contains `index.html`. Update this wiki index when new folders are added.
