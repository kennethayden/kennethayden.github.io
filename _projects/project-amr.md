---
name: LiDAR Data Fusion for Improved AMR Perception
tools: [ROS 2, 3D LiDAR, Cooperative Perception, AMR Pathing]
image: /assets/media/amr/amr.png
description: Cooperative perception framework in ROS 2 bridging an overhead LiDAR to an AMR to eliminate a 70 cm near-field blind zone.
---

Autonomous Mobile Robots (AMRs) rely on 3D LiDAR to navigate dynamic, human-shared indoor environments.
LiDAR sensors have a physical minimum detection range which increases the risk of collisions with near-field humans.
In our case, the AMR had a blind zone of about 70 cm. Humans within this zone are not detected and therefore not avoided.

Our solution to this near-field blind zone was to utilize a cooperative perception framework implemented in ROS 2 using machine-to-machine communication to bridge data from an overhead ceiling-mounted LiDAR
to the AMR's LiDAR.

This solution provides a real-time perception layer for active human detection, solving the blind zone issue without the need for modifications to the vehicle itself.

### Overview

<div class="row text-center">
  <div class="col-md-6 mb-3">
    <h4>AMR:</h4>
    <img alt="AMR hardware" src="/assets/media/amr/amr.png" class="img-fluid" />
  </div>
  <div class="col-md-6 mb-3">
    <h4>Overhead LiDAR:</h4>
    <img alt="Overhead LiDAR setup" src="/assets/media/amr/crane.jpeg" class="img-fluid" />
  </div>
</div>

### Behavior Comparison

Without human detection: The human steps into the AMR's physical blind zone from around a corner and does not react.

<video controls muted class="w-100 mb-4">
  <source src="/assets/media/amr/no-detection.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

With human detection: The human steps into the AMR's blind zone and stops accordingly to replan its path.

<video controls muted class="w-100 mb-4">
  <source src="/assets/media/amr/detection.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

<div class="mt-5 pt-3"></div>

### Point Cloud Detection

<div class="row text-center justify-content-center mb-4">
  <div class="col-md-5">
    <h4>Human in blind zone:</h4>
    <img alt="Human in blind zone" src="/assets/media/amr/blind-spot.png" class="img-fluid w-100" />
  </div>
</div>

<div class="row text-center">
  <div class="col-md-6 mb-3">
    <h4>Without human detection:</h4>
    <p class="mb-2">Blind zone appears empty.</p>
    <img alt="Without human detection point cloud" src="/assets/media/amr/no-detection-pcd.png" class="img-fluid w-100" />
  </div>
  <div class="col-md-6 mb-3">
    <h4>With human detection:</h4>
    <p class="mb-2">Human highlighted in red appears in the blind zone.</p>
    <img alt="With human detection point cloud" src="/assets/media/amr/detection-pcd.png" class="img-fluid w-100" />
  </div>
</div>