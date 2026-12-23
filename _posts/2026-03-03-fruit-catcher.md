---
title: "Fruit Catcher : An investigation in Discrete RL Control"
excerpt: "Comparative study of DQN and VPG algorithms applied to a game environment."
categories:
  - personal
  - projects
tags:
  - rl
  - deep learning
  - control
  - research
  - open-source
header:
  teaser: /assets/images/environnement.png
  overlay_image: /assets/images/environnement.png
---

<style>
  /* 2. ANIMATION SCROLL REVEAL */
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
{% include video id="F7JW8UDi7RE" provider="youtube" %}
<div class="reveal" markdown="1">

The objective of this project was to train an agent to play a simple game (catching fruits while dodging bombs). This also provided an opportunity to conduct a brief comparative study of two basic RL algorithms: Vanilla Policy Gradient and Deep Q-Network.

This was a highly instructive experience, it opened my horizons to new control methods, which I plan to apply to physical systems in the future, rather than just virtual environments.

Below, you will find the complete technical report detailing the methodology, the different approaches that I tried, and final test results. You can scroll through the document directly on this page on the laptop version of the site.

This project is open-source, the source code is available on my [GitHub repository](https://github.com/hack-gazaliou/Pytorch-Reinforce-Catch).


</div>

<div class="reveal">
<iframe src="/assets/docs/Report_fruit_catcher.pdf" width="100%" height="800px" style="border: 1px solid #ccc; border-radius: 5px; margin-top: 20px;">
    This browser does not support embedded PDFs. Please download the PDF to view it: <a href="/assets/docs/Report_fruit_catcher.pdf">Download PDF</a>.
</iframe>

<div style="text-align: center; margin-top: 20px;">
  <a href="/assets/docs/Report_fruit_catcher.pdf" target="_blank" class="btn btn--primary">
    <i class="fas fa-download"></i> Download Full Report
  </a>
</div>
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
      threshold: 0.15 
    });

    const hiddenElements = document.querySelectorAll('.reveal');
    hiddenElements.forEach((el) => observer.observe(el));
  });
</script>
