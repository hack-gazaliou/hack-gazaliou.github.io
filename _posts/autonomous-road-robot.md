---
title: "Autonomous Road Robot : overtaking and reverse parking"
excerpt: "A differential-drive robot on a PSoC 6 that overtakes a car, stops at a crosswalk, finds a free spot and reverses into it."
categories:
  - personal
  - projects
tags:
  - robotics
  - embedded
  - control
  - psoc
header:
  teaser: /assets/images/road-teaser.png
  overlay_image: /assets/images/road-banner.png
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

<div style="max-width: 360px; margin: 20px auto; aspect-ratio: 9 / 16;">
  <iframe src="https://www.youtube.com/embed/voyVI_1_gj8" title="Autonomous road robot demo"
          style="width: 100%; height: 100%; border: 0;" allowfullscreen></iframe>
</div>

<div class="reveal" markdown="1">

This was the final project of the GPA771 course (applied mechatronics) at ÉTS Montréal, done with [Abderrahim Kharraze](LINKEDIN_URL_1) and [Paul Kitenge Bampole](LINKEDIN_URL_2).

## The mission

On a small road circuit, the robot had to, on its own:

1. detect a parked car at an unknown position and overtake it;
2. turn and stop at a crosswalk, then restart on a button press;
3. enter a parking aisle, find a free spot and reverse into it.

All of this without touching anything or leaving the road, and as fast as possible.

**Hardware:** PSoC 6, two DC motors with encoders, a LiDAR on a servo, a sonar and an infrared line sensor.

## Software: a state machine

The code (in C) is a state machine running every 10 ms: search for the car, overtake, turn, wait, enter, search for a spot, park, stop. Each sensor is only read in the states where it is useful, which keeps the loop short.

![Mission state machine](/assets/images/road-state-machine.png)

</div>

<div class="reveal" markdown="1">

## Motion control

Two nested loops:

- an **outer loop** (Kanayama controller) compares the robot pose, estimated from the encoders, with a reference and outputs linear and angular speeds. This suits a robot that cannot move sideways;
- an **inner loop** (PI with feedforward, one per wheel) makes each wheel follow its speed.

![Control architecture](/assets/images/road-control.png)

## Detecting the car

**Problem:** our LiDAR was not reliable at short range.
**Solution:** the LiDAR handles detection between 38 and 65 cm, and the sonar takes over below that. Three consecutive readings are required, so a single glitch cannot start the maneuver.

## Overtaking

**Problem:** a sharp lane change makes the wheels slip, which ruins the odometry. A long one wastes time.
**Solution:** the lateral move follows a 5th-order polynomial, with zero lateral speed and acceleration at both ends:

`s(u) = 10u³ - 15u⁴ + 6u⁵`

Its length is computed so that the outer wheel stays below its speed limit: about 58 cm for a 27 cm lane change. The return starts as soon as the car is cleared.

![Overtaking trajectory](/assets/images/road-overtake.png)

## The crosswalk

**Problem:** braking in one step caused small slips, and the heading error carried over to the parking phase.
**Solution:** the robot slows down before reaching the line, then stops once the infrared sensor confirms it three times.

</div>

<div class="reveal" markdown="1">

## Finding a free spot

The LiDAR turns to the side and scans while the robot drives along the aisle.

- **Problem:** readings taken while the servo is still moving are wrong. **Solution:** the servo turns during the approach, and measurements are ignored for 0.3 s after each command.
- **Problem:** one long reading does not mean there is a free spot. **Solution:** the encoders measure how long the opening is. It must reach 30 cm.
- **Problem:** the robot drifts slightly away from the cars. **Solution:** the "free" distance threshold goes from 40 to 44 cm further down the aisle.
- **Problem:** the LiDAR sits ahead of the wheel axis and points slightly forward. **Solution:** a geometric correction (about 6.6 cm) to find the real center of the spot.

![Free spot detection](/assets/images/road-scan.png)

## Reverse parking

We chose to park **in reverse**: the robot sees the whole spot while driving past it, then only changes direction once. The maneuver is a quarter circle (20 cm radius) followed by a 22 cm straight line, with no stop in between. The wheel integrators are reset when the direction changes.

![Reverse parking maneuver](/assets/images/road-parking.png)

</div>

<div class="reveal" markdown="1">

## Results

The robot completed the mission and was among the fastest of the class. Parking succeeded five times in a row.

![Path reconstructed from odometry](/assets/images/road-path.png)

*This path comes from the robot's own odometry, not from an external measurement.*

## Limitations

- **Fixed entry turn.** The crosswalk was slightly moved on demo day, so the robot entered the aisle too close to the cars and missed the first bonus spot. Using the LiDAR to measure the distance to the wall would have fixed this.
- **Far obstacle.** If the parked car is far down the road, the robot may not finish returning to its lane before the turn.
- **Heading drift.** Stopping at the crosswalk can still shift the heading slightly, and odometry alone cannot correct it.
- **Open-loop finish.** The final reverse stops after a computed duration, not on a measured position.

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
