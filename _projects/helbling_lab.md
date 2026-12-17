---
layout: project
title: Helbling Robotics Research Lab
description: Gammabot brake development · Cornell Systems Engineering M.Eng.
summary: Designed and built a lightweight, actuated water brake for Gammabot, from mechanism design to on-water testing.
order: 2
technologies: [Mechanical Design, Carbon Fiber Fabrication, Experimental Testing]
image: /assets/images/helbling-completed-assembly.jpg
---

<figure class="lab-hero lab-hero-final">
  <img src="{{ '/assets/images/helbling-completed-assembly.jpg' | relative_url }}" alt="Completed Gammabot brake assembly with carbon-fiber chassis, voice-coil actuator, and brake plate" width="1600" height="1200" fetchpriority="high">
  <figcaption>Completed brake assembly with the actuator and linkage integrated into Gammabot’s frame.</figcaption>
</figure>

## A brake for Gammabot

Gammabot travels along the water surface using flapping wings, but cannot generate reverse thrust to stop. For my M.Eng. project with Lucca Correia, I helped develop a lightweight brake that rotates into the water to increase drag.

Our final assembly combines a **voice-coil actuator, carbon-fiber brake plate, and Kapton flexure linkage**. Reversing the actuator current deploys or retracts the brake. The linkage converts roughly 2 mm of actuator travel into a 90° plate rotation, allowing the brake to clear the water when raised.

## Braking on the water

The high-speed camera footage below shows the braking test on the water. It captures the robot’s motion along the guide rail as the brake engages.

<figure class="lab-video lab-video-final">
  <video controls muted playsinline preload="metadata" poster="{{ '/assets/images/helbling-final-water-braking-poster.jpg' | relative_url }}" aria-label="High-speed camera footage of Gammabot braking in water">
    <source src="{{ '/assets/videos/helbling-final-water-braking.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video. <a href="{{ '/assets/videos/helbling-final-water-braking.mp4' | relative_url }}">Watch the braking test.</a>
  </video>
  <figcaption>High-speed camera footage of the water-braking test, December 2026. <a href="{{ '/assets/videos/helbling-final-water-braking.mp4' | relative_url }}">Open video</a>.</figcaption>
</figure>

## Design and results

We fabricated the carbon-fiber frame and brake components, wound the actuator coil, and calibrated the linkage during assembly. The main challenges were keeping the coil from binding and overcoming surface tension as the brake lifted out of the water.

Earlier guide-rail tests at 2 mm and 5 mm immersion depths reduced the **estimated stopping distance to about one-third of the no-brake baseline**. Those trials started with the brake already submerged; they establish the braking concept rather than a measured stopping-distance result for the final actuated assembly.

<details class="lab-previous-test">
  <summary>View preliminary braking results</summary>
  <figure class="lab-results">
    <a href="{{ '/assets/images/helbling-brake-results.png' | relative_url }}"><img src="{{ '/assets/images/helbling-brake-results.png' | relative_url }}" alt="Preliminary normalized velocity versus distance for 2 mm, 5 mm, and no-brake trials" loading="lazy" width="1932" height="1216"></a>
    <figcaption>Preliminary tests with the brake already submerged.</figcaption>
  </figure>
</details>
