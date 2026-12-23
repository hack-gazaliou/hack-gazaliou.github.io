---
title: "Furuta Pendulum : LQR control, from equations to hardware"
excerpt: "A solo project to master LQR control on a notoriously unstable system: modelling, simulation, then a physical build."
categories:
  - personal
  - projects
tags:
  - control
  - lqr
  - matlab
  - simulink
  - modelling
header:
  teaser: /assets/images/pendulum-teaser.png
  overlay_image: /assets/images/pendulum-banner.png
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

<div class="reveal" markdown="1">

This is a solo project with one goal: to master **LQR control** on a notoriously unstable system, the Furuta pendulum (a rotary inverted pendulum).

I plan to build it for real. The simulation is only the first part of the project, not the whole of it.

## Step 1: are my equations right?

I derived the dynamics by hand with the Lagrangian method. Before designing any controller, I implemented these equations in MATLAB and simulated them to check that the pendulum behaves as it should. It does.

<div style="max-width: 360px; margin: 20px auto; aspect-ratio: 9 / 16;">
  <iframe src="https://www.youtube.com/embed/G4h2TY9p5c0" title="Furuta pendulum dynamics simulation"
          style="width: 100%; height: 100%; border: 0;" allowfullscreen></iframe>
</div>
<iframe src="/assets/docs/furuta-pendulum-equations.pdf" width="100%" height="800px" style="border: 1px solid #ccc; border-radius: 5px; margin-top: 20px;">
</iframe>
[Read the full equations (PDF)](/assets/docs/furuta-pendulum-equations.pdf){: .btn .btn--primary target="_blank"}

</div>

<div class="reveal" markdown="1">

## Step 2: closing the loop with LQR

The model is linearized around the upright position, the LQR gain is computed from it, and the closed loop is simulated in Simulink.

![Closed-loop Simulink model](/assets/images/pendulum-simulink.png)

In simulation, the controller still recovers from an initial error of **45°**, far outside the zone where the linearization is valid. The larger the error, the more effort the motor has to provide, so what works on the real system will depend on the motor I choose.

The graphs below use an initial error of **15°**, which is the zone where a future swing-up phase should hand over to the LQR.

![q1, q2 and their derivatives for a 15 degree initial error](/assets/images/pendulum-response-15deg.png)

The pendulum is back upright in about **0.2 s**, with an overshoot of about 3°. The arm moves up to about 33° to catch it, then returns to its starting position in about 3.5 s.

## Step 3: sizing the motor

The same simulation helps me size the BLDC motor for the physical version. Using estimated inertias, I plot the operating points the motor has to reach, again for a 15° initial error.

![Motor operating points](/assets/images/pendulum-motor-points.png)

## Next: the physical build

Choose the motor, build the pendulum, and see how well the controller holds up against reality.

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
