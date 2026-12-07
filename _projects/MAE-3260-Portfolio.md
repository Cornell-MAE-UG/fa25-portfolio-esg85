---
layout: project
title: PlaneX
description: Autonomous aircraft holding pitch attitude under simple vertical gusts.
image: /assets/images/plane-photo.jpg
---

<style>
.toc-box {
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 1rem 1.25rem;
  margin: 1rem 0 2rem 0;
  background: #fafafa;
}

.toc-box ul {
  margin: 0.5rem 0 0 1.2rem;
}

.section-card {
  margin: 2rem 0 3rem 0;
  padding: 1.25rem;
  border: 1px solid #e5e5e5;
  border-radius: 12px;
  background: white;
}

.pdf-frame {
  width: 100%;
  height: 75vh;
  border: 0;
  margin-top: 1rem;
}

.jump-link {
  text-decoration: none;
  font-weight: 600;
}

.jump-link:hover {
  text-decoration: underline;
}
</style>

## Abstract

We will study how an autonomous aircraft will hold its pitch attitude when affected by a vertical gust. We picked this as it parallels the autonomous cars studied in MAE 3260, while applying the similar tools to a system with lightly damped, oscillatory dynamics. We will linearize the longitudinal equations of motion about steady, level flight and use the short period approximation. This gives a low order model in angle of attack, pitch rate, and pitch angle. This is driven by elevator deflection using published stability derivatives for a light general aviation aircraft. A gust will be modeled as a change in angle of attack, applied either as a step or as a short sinusoid lasting a few cycles. The sinusoid’s frequency will be swept near the short period natural frequency to show resonance. We will study the ODE’s and TFs of the pitch dynamics, build block diagrams and a state space model, design feedback controllers, and simulate the whole system in MATLAB. We will then compare the open-loop and closed-loop responses to the same gust cases using settling time, peak pitch error and steady state error.


<!-- <div class="toc-box">
  <strong>Contents</strong>
  <ul>
    <li><a class="jump-link" href="#client-pitch">Client Pitch</a></li>
    <li><a class="jump-link" href="#functional-prototype">Functional Prototype</a></li>
    <li><a class="jump-link" href="#client-report">Client Report</a></li>
  </ul>
</div> -->

<div id="client-pitch" class="section-card">
  <h2>Client Pitch</h2>

  <p>
    This milestone presents the original design concept, intended user need, and early validation plan for the spotted lanternfly trap.
  </p>

  <p>
    <a href="{{ '/assets/Batties_ClientPitch.pdf' | relative_url }}" target="_blank" rel="noopener">
      Open Client Pitch PDF
    </a>
  </p>

  <iframe
    src="{{ '/assets/Batties_ClientPitch.pdf' | relative_url }}"
    class="pdf-frame"
    loading="lazy">
  </iframe>
</div>

<!-- <div id="functional-prototype" class="section-card">
  <h2>Functional Prototype</h2>

  <h4>Purpose of the Prototype</h4>
  <p>
    The functional prototype was built to test whether a rotating fan-and-platform mechanism could move spotted lanternfly-sized objects into collection slots while maintaining smooth motion and acceptable mechanical clearance.
  </p>

  <h4>What Was Tested</h4>
  <ul>
    <li>Whether the fan moved smoothly through the bristled regions</li>
    <li>Whether the system could operate in the target low-speed range</li>
    <li>Whether friction between the fan and plate was manageable</li>
    <li>Whether bending or warping affected the mechanism</li>
    <li>Whether SLF-sized objects could actually be moved into the trap openings</li>
  </ul>

  <h4>Outcome</h4>
  <p>
    The prototype showed that the concept can move SLF-sized objects, but the wooden construction created important limitations. The fan required substantially more force to move through the bristled regions than through flat regions, indicating that the motion was not yet smooth enough. Manual cranking demonstrated that low-speed operation was possible, but motor testing was postponed. We also observed friction, bending, and spacing issues that affected reliability and capture efficiency.
  </p>

  <p>
    Based on these results, the next design iteration will likely replace wood with more precise or flexible materials, improve bristle geometry and spacing, and add better structural support such as a bearing.
  </p>

  <p>
    <a href="{{ '/assets/ODP_5.pdf' | relative_url }}" target="_blank" rel="noopener">
      Open Functional Prototype PDF
    </a>
  </p>

  <iframe
    src="{{ '/assets/ODP_5.pdf' | relative_url }}"
    class="pdf-frame"
    loading="lazy">
  </iframe>
</div>

<div id="client-report" class="section-card">
  <h2>Client Report</h2>

  <p>
   This report presents the final prototype for the SLF trap. The problem is that SLF can severely damage grape vines and reduce harvests, so we designed a portable, low-maintenance trap to capture them before they reach vineyards. The final design is a motorized spinning trap: a bristled fan pushes SLF through slots into a liquid-filled basin, with a rotating slot cover preventing escape, plus latches for cleaning, a roof hook for hanging, and a tripod option for field placement. Testing showed the fan could move SLF-sized objects into the slots, the motor had enough torque, and the mechanism ran consistently with minimal wear, while staying under budget. We recommend improving bristle spacing, reinforcing the motor mount, adding solar power, and testing attractants, capture rate, and fan speed in future field trials.
  </p>

  <p>
    <a href="{{ '/assets/O6_Exhibit_ClientReport.pdf' | relative_url }}" target="_blank" rel="noopener">
      Open Client Report PDF
    </a>
  </p>

  <iframe
    src="{{ '/assets/O6_Exhibit_ClientReport.pdf' | relative_url }}"
    class="pdf-frame"
    loading="lazy">
  </iframe>
</div> -->