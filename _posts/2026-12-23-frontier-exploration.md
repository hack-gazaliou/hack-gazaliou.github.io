---
title: "Autonomous Exploration : Frontier-based mapping with a real robot"
excerpt: "A differential-drive robot with a 2D LiDAR that explores and maps an unknown environment on its own, using ROS 2."
categories:
  - academic
  - projects
tags:
  - robotics
  - ros2
  - slam
  - path planning
  - control
header:
  teaser: /assets/images/frontier-teaser.png
  overlay_image: /assets/images/frontier-teaser.png
---

<style>
  /* SCROLL REVEAL ANIMATION */
  .reveal {
    opacity: 0;
    transform: translateY(50px);
    transition: all 0.8s cubic-bezier(0.5, 0, 0, 1);
  }
  .reveal.active {
    opacity: 1;
    transform: translateY(0);
  }
</style>

{% include video id="QaIM-bHECQA" provider="youtube" %}

<div class="reveal" markdown="1">

The goal of this project was simple to state: put a robot in an unknown environment and let it build the map by itself. Our robot is a differential-drive robot equipped with a 2D LiDAR.

I did this project with [Merwan Mati]([LINKEDIN_URL](https://www.linkedin.com/in/merwanmati/)) as the final project of the GPA778 course at ÉTS Montréal.

## The idea: go where the map ends

We used **frontier-based exploration** (Yamauchi, 1997). A *frontier* is the boundary between space the robot knows is free and space it has not seen yet. If the robot keeps driving to frontiers, the map keeps growing. When no frontier is left, the exploration is over.

## Software architecture

The map is built live by `slam_toolbox`, and an EKF fuses wheel odometry and IMU data. Our `frontier_explorer` node reads the map, picks a target and sends waypoints to the motion controller.

![ROS 2 architecture](/assets/images/frontier-architecture.png)

</div>

<div class="reveal" markdown="1">

## 1. Detecting frontiers

The map is an occupancy grid with 5 cm cells: free, unknown or occupied. We treat it as an image:

- grow the unknown area by one step, and keep the free cells it now touches;
- grow the walls by 3 cells (15 cm), and remove any candidate inside this margin.

The second step avoids targets stuck against a wall, where the robot could scrape.

![Frontier detection steps](/assets/images/frontier-detection.png)

## 2. Clustering with BFS

A list of cells is not a destination yet. A breadth-first search (including diagonal neighbors) groups touching cells into clusters. Clusters with fewer than 5 cells are treated as noise and dropped.

## 3. Computing centroids

Each cluster gets a centroid. The average position can fall inside a wall (think of an L-shaped frontier), so we snap it to the closest cell that really belongs to the cluster.

![BFS clustering and target selection](/assets/images/frontier-clustering.png)

## 4. Choosing the target

We simply pick the **closest** centroid. Small clusters are already filtered out, and this gives a natural behavior: the robot finishes the area around it instead of jumping across the map.

</div>

<div class="reveal" markdown="1">

## 5. Planning the path with A*

A straight line to the target often crosses a wall, so we plan on the grid with A*. It explores cells in order of *cost so far + estimated remaining distance*, which finds a cheap path without searching the whole map.

We added two rules:

- walls (with their 3-cell margin) and unknown cells are forbidden;
- cells within 6 cells of a wall cost 5 times more, which keeps the robot near the middle of corridors.

## 6. Simplifying with RDP

A* returns a long chain of cells. The Ramer-Douglas-Peucker (RDP) algorithm keeps only the points that matter: it removes those that deviate less than 10 cm from a straight segment.

![A* path and RDP simplification](/assets/images/frontier-astar-rdp.png)

## 7. Sending the waypoints

The path is computed in the `map` frame, but the controller works in the `odom` frame. Each waypoint is converted, then published one at a time. The next one is sent when the robot is within 25 cm. If it cannot get there within 30 seconds, the target is blacklisted.

## 8. Cancelling bad goals early

In practice, we noticed that distant goals, in poorly mapped areas, could lead the robot straight into walls. So once the robot is within **1.5 m**, we check the goal again against the updated map. If it turns out to be too close to a wall (less than 17.5 cm), we cancel it and pick a new one.

![Autonomous loop flowchart](/assets/images/frontier-flowchart.png)

</div>

<div class="reveal" markdown="1">

## Limitations and next steps

- **Motion controller.** A polar controller drives to each waypoint separately, so we do not really control the trajectory between them. I am currently replacing it with **pure pursuit**, which follows the whole path.
- **Glass.** The 2D LiDAR sees through windows, which creates false free space behind them.
- **Target choice.** Ranking frontiers by the real A* path length, rather than straight-line distance, would be smarter.

</div>

<script>
  document.addEventListener("DOMContentLoaded", function() {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('active');
          observer.unobserve(entry.target);
        }
      });
    }, {
      threshold: 0.05
    });

    document.querySelectorAll('.reveal').forEach((el) => observer.observe(el));
  });
</script>
