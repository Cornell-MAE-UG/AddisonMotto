---
layout: project
title: Helbling Robotics Research Lab
description: Brake development for the Gammabot · Cornell Systems Engineering M.Eng.
summary: Designed and built a lightweight, actuated water brake for the Gammabot, from mechanism design to on-water testing.
order: 2
technologies: [Mechanical Design, Carbon Fiber Fabrication, Experimental Testing]
image: /assets/images/helbling-completed-assembly.jpg
---

The [Helbling Robotics Lab at Cornell](https://helbling-lab.ece.cornell.edu/) develops insect-scale robots designed to operate autonomously in real-world environments.

<div class="lab-hero-pair">
<figure class="lab-hero">
  <img src="{{ '/assets/images/helbling-gammabot-hardware.png' | relative_url }}" alt="The Gammabot with electronics, wing mechanisms, and lightweight supporting frame" width="1162" height="1152" loading="lazy">
  <figcaption>The Gammabot weighs less than 1 gram, shown here with its wings, electronics, and chassis.</figcaption>
</figure>
<figure class="lab-hero lab-hero-final">
  <img src="{{ '/assets/images/helbling-completed-assembly.jpg' | relative_url }}" alt="Completed brake assembly for the Gammabot with carbon-fiber chassis, voice-coil actuator, and brake plate" width="1600" height="1200" fetchpriority="high">
  <figcaption>Completed brake assembly for the Gammabot, an insect-scale robot weighing less than 1 gram.</figcaption>
</figure>
</div>

## A brake for the Gammabot

The Gammabot travels along the water surface using flapping wings, but cannot generate reverse thrust to stop. For my M.Eng. project, I helped develop a lightweight brake that rotates into the water to increase drag.

Our final assembly combines a **voice-coil actuator, carbon-fiber brake plate, and Kapton flexure linkage**. The entire braking mechanism weighed **250 milligrams (0.25 g)**. Reversing the actuator current deploys or retracts the brake. The linkage converts roughly 2 mm of actuator travel into a 90° plate rotation, allowing the brake to clear the water when raised.

## Braking on the water

We tracked the Gammabot at **1,000 frames per second** across four braking trials. A blower accelerated the robot between guide channels, and an Arduino-controlled driver deployed the brake. The blower remained on throughout braking.

<figure class="lab-video lab-video-final">
  <video controls muted playsinline preload="metadata" poster="{{ '/assets/images/helbling-final-water-braking-poster.jpg' | relative_url }}" aria-label="High-speed camera footage of the Gammabot braking in water">
    <source src="{{ '/assets/videos/helbling-final-water-braking.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video. <a href="{{ '/assets/videos/helbling-final-water-braking.mp4' | relative_url }}">Watch the braking test.</a>
  </video>
  <figcaption>High-speed camera footage of the water-braking test, December 2026. <a href="{{ '/assets/videos/helbling-final-water-braking.mp4' | relative_url }}">Open video</a>.</figcaption>
</figure>

## Mechanism design

We chose a carbon-fiber plate to generate water drag with little added mass, and a voice-coil actuator for reversible motion within the available stroke and current limits. A carbon-fiber pivot rod supports the plate while the Kapton strip transmits motion. Better control could also help the Gammabot pause while communicating through wing-generated surface ripples.

<div class="lab-gallery">
  <figure>
    <a href="{{ '/assets/images/helbling-final-assembly-cad.png' | relative_url }}"><img src="{{ '/assets/images/helbling-final-assembly-cad.png' | relative_url }}" alt="CAD view of the brake mechanism within the Gammabot’s frame" loading="lazy" width="1890" height="960"></a>
    <figcaption>Final CAD assembly of the Gammabot with the voice-coil actuator, Kapton linkage, and pivoting carbon-fiber brake plate.</figcaption>
  </figure>
</div>

## Fabrication and coil testing

We laser-cut the frame and structural parts from a six-ply, 0.337 mm carbon-fiber laminate made in the lab. Carbon-fiber reinforcement kept the actuator’s magnet plates from bowing into the coil gap.

We wound fine copper wire around a lightweight spool and tested its travel inside the magnet housing. Early coils bound where the winding was too thick. A later coil, with approximately 190 turns, moved freely and drove the brake linkage.

<figure class="lab-video">
  <video controls muted playsinline preload="metadata" poster="{{ '/assets/images/helbling-actuator-poster.jpg' | relative_url }}" aria-label="Actuator motion demonstration for the Gammabot">
    <source src="{{ '/assets/videos/helbling-actuator.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video. <a href="{{ '/assets/videos/helbling-actuator.mp4' | relative_url }}">Watch the actuator demonstration.</a>
  </video>
  <figcaption>Actuator motion before full-system assembly.</figcaption>
</figure>

## Assembly and flexure test

The benchtop test shows the actuator and Kapton flexure working together. We calibrated the linkage with the brake fully deployed so the available actuator stroke could lift the plate clear of the water. Testing also showed water clinging to the rising plate, a surface-tension effect the initial lift-force model underestimated.

<figure class="lab-video lab-video-portrait">
  <video controls muted playsinline preload="metadata" poster="{{ '/assets/images/helbling-assembly-flexure-poster.jpg' | relative_url }}" aria-label="Benchtop test of the Gammabot brake assembly and flexure">
    <source src="{{ '/assets/videos/helbling-assembly-flexure.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video. <a href="{{ '/assets/videos/helbling-assembly-flexure.mp4' | relative_url }}">Watch the assembly and flexure test.</a>
  </video>
  <figcaption>Benchtop test of the brake assembly and flexure, November 2026.</figcaption>
</figure>

## Integrated water demonstration

This earlier view shows the assembled mechanism deploying on the water, complementing the overhead high-speed footage above.

<figure class="lab-video lab-video-water">
  <video controls muted playsinline preload="metadata" poster="{{ '/assets/images/helbling-water-brake-poster.jpg' | relative_url }}" aria-label="The Gammabot operating on the water and deploying its brake">
    <source src="{{ '/assets/videos/helbling-water-brake-deployment.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support embedded video. <a href="{{ '/assets/videos/helbling-water-brake-deployment.mp4' | relative_url }}">Watch the Gammabot deploy its brake on the water.</a>
  </video>
  <figcaption>The Gammabot operating on the water with the brake deploying, December 2026.</figcaption>
</figure>

## Results

We analyzed four trials, detecting deployment from the brake’s changing dark-pixel footprint and fitting drag while accounting for blower thrust and passive resistance.

- **Deployment:** the image-based 90% threshold was reached in **9.99 ± 0.65 ms** (mean ± sample standard deviation).
- **Half entry speed:** reached after an average of **32.0 ms and 8.33 mm**, measured from the first visible brake motion.
- **75% reduction from peak speed:** reached after an average of **52.4 ms and 8.92 mm**, measured from the subsequent speed peak.

<figure class="lab-results">
  <a href="{{ '/assets/images/helbling-deployment-repeatability.png' | relative_url }}" aria-label="Enlarge the deployment repeatability graph"><img src="{{ '/assets/images/helbling-deployment-repeatability.png' | relative_url }}" alt="Four trials reached the 90 percent pixel-count drop threshold in 9.38 to 10.57 milliseconds, averaging 9.99 milliseconds" loading="lazy" width="1428" height="420"></a>
  <figcaption>Deployment repeatability: the changing pixel count measures the brake’s rotation. Select either graph to enlarge.</figcaption>
</figure>

<figure class="lab-results">
  <a href="{{ '/assets/images/helbling-braking-speed-distance.png' | relative_url }}" aria-label="Enlarge the speed versus distance graph"><img src="{{ '/assets/images/helbling-braking-speed-distance.png' | relative_url }}" alt="Speed versus distance from deployment for four trials, showing rapid slowing followed by continued motion above the 5 percent target while the blower remained on" loading="lazy" width="1428" height="378"></a>
  <figcaption>Measured speed versus distance from deployment. Continued blower thrust kept all four trials above the 5% stopping target.</figcaption>
</figure>

With forward thrust removed, the fitted drag model predicts **17.4 mm to reach 5% of peak speed**, within the **60 mm target**. This is a prediction, not a measured stop, and excludes distance traveled during deployment. More trials and tests without blower thrust are needed to validate it.
