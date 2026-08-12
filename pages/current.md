---
layout: page
title: Current Projects
permalink: /current/
---

<style>
  .page-content {
    --accent: #1e5fa8;
    --accent-light: #a9c3e3;
    --text: #333;
    --text-muted: #666;
    color: var(--text);
  }
  .page-title {
    margin-bottom: 2rem;
  }
  .project-section {
    margin-bottom: 4rem;
  }
  .project-section h3 {
    margin-bottom: 0.5rem;
    color: var(--accent);
  }
  .project-figure {
    margin: 1rem 0;
    text-align: center;
    padding: 0 4px;
  }
  .project-figure img,
  .project-figure video {
    width: 100%;
    max-width: 720px;
    height: auto;
    border: 1px solid #ddd;
  }
  .project-figure figcaption {
    margin-top: 0.5rem;
    font-size: 0.9rem;
    color: var(--text-muted);
    font-style: italic;
  }
  .subproject-section {
    margin-top: 1.5rem;
    padding-left: 1.25rem;
    border-left: 3px solid var(--accent-light);
  }
  .subproject-section h4 {
    margin-bottom: 0.4rem;
    color: var(--text);
  }
</style>

<div class="project-section">
  <h3>Synchronized iEEG, EEG, and motion capture in freely walking DBS patients</h3>
  <figure class="project-figure">
    <video autoplay muted loop playsinline poster="{{ '/assets/images/fig1_poster.png' | relative_url }}">
      <source src="{{ '/assets/images/fig1_freeze.mp4' | relative_url }}" type="video/mp4">
    </video>
    <figcaption>A freezing episode: VR view, motion-capture skeleton, shank acceleration, freeze index, and simultaneous scalp and intracranial EEG.</figcaption>
  </figure>

  <!-- Sub-projects hidden until written up. Each needs a sentence or two.
  <div class="subproject-section">
    <h4>Basal Ganglia Dysfunction During Freezing of Gait</h4>
    <p></p>
  </div>

  <div class="subproject-section">
    <h4>Basal Ganglia Correlates of Dual-Task Walking</h4>
    <p></p>
  </div>
  -->
</div>

<div class="project-section">
  <h3>Detecting freezing of gait with machine learning</h3>
  <figure class="project-figure">
    <video autoplay muted loop playsinline poster="{{ '/assets/images/fig2_poster.png' | relative_url }}">
      <source src="{{ '/assets/images/fig2_model.mp4' | relative_url }}" type="video/mp4">
    </video>
    <figcaption>A freezing episode during obstacle crossing: leg kinematics, walking path, and freezing probability from boosted-tree and CNN classifiers compared with the annotated episode.</figcaption>
  </figure>
</div>

<div class="project-section">
  <h3>Cortical dynamics of gait control in Parkinson's disease</h3>
  <figure class="project-figure">
    <img src="{{ '/assets/images/ersp_beta_sub_fog_data_selfBase_visu.gif' | relative_url }}" alt="Animated scalp topography of beta-band EEG activity during Parkinsonian gait with cues">
    <figcaption>Beta-band scalp topography across the gait cycle during visually cued walking in PD patients with freezing of gait.</figcaption>
  </figure>
</div>

<div class="project-section">
  <h3>Extracting gait metrics from overground walking</h3>
  <figure class="project-figure">
    <img src="{{ '/assets/images/HS_extraction_example_ui.png' | relative_url }}" alt="Gait analysis interface showing right and left heel signals with detected heel strikes and a bird's-eye walking path">
    <figcaption>Detected heel strikes on left and right heel signals, with the reconstructed walking path.</figcaption>
  </figure>
</div>
