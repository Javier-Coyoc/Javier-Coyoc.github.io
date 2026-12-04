---
layout: page
title: "ClearType"
permalink: /
---

<style>
  html {
    scroll-behavior: smooth;
  }

  /* Hide Jekyll default headers & titles */
  .page-header,
  .page-title,
  .post-title,
  .entry-title,
  .page-description,
  .post-description,
  .site-description,
  .page-content > header,
  .page-content > hr:first-of-type,
  article > header,
  article > hr:first-of-type {
    display: none !important;
  }

  /* Widen main content area */
  .site-content,
  .page-content,
  .wrapper,
  .inner,
  main,
  article,
  .post-content {
    max-width: 880px !important;
    width: 92% !important;
    margin-left: auto !important;
    margin-right: auto !important;
  }

  /* Global body text legibility enhancements */
  .post-content p, 
  .post-content li {
    font-size: 1.1rem !important;
    line-height: 1.75 !important;
    color: #334155;
  }

  /* Hero Section */
  .hero-card {
    text-align: center;
    padding: 2.5rem 1.5rem;
    background: #f8fafc;
    border: 1px solid #e2e8f0;
    border-radius: 12px;
    margin-bottom: 2.5rem;
  }
  .hero-tagline {
    font-size: 1.5rem;
    font-weight: 600;
    color: #475569;
    max-width: 750px;
    margin: 0 auto 1.5rem auto;
    line-height: 1.5;
  }

  /* Quick Nav Pills */
  .nav-pills {
    display: flex;
    justify-content: center;
    gap: 0.6rem;
    flex-wrap: wrap;
  }
  .nav-pill {
    background: #0f172a;
    color: #ffffff !important;
    padding: 8px 18px;
    border-radius: 20px;
    text-decoration: none !important;
    font-weight: 600;
    font-size: 0.9rem;
    transition: background 0.2s ease;
  }
  .nav-pill:hover {
    background: #1e293b;
  }

  /* Team Member Cards */
  .team-grid {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 1.5rem;
    margin-bottom: 3rem;
  }
  .team-card {
    background: #262626;
    border: 1px solid #3f3f46;
    border-radius: 8px;
    padding: 1.5rem 1rem;
    width: 220px;
    text-align: center;
    color: #ffffff;
    box-shadow: 0 4px 6px rgba(0,0,0,0.2);
  }
  .team-avatar {
    width: 95px;
    height: 95px;
    border-radius: 50%;
    overflow: hidden;
    margin: 0 auto 1rem auto;
    background: #3f3f46;
  }
  .team-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  /* Phase Tab Navigation */
  .phase-tabs {
    display: flex;
    justify-content: center;
    gap: 0.5rem;
    flex-wrap: wrap;
    margin: 2rem 0;
    border-bottom: 2px solid #e2e8f0;
    padding-bottom: 1rem;
  }
  .tab-btn {
    background: #f1f5f9;
    color: #334155;
    border: 1px solid #cbd5e1;
    padding: 10px 20px;
    border-radius: 8px;
    font-weight: 600;
    font-size: 0.95rem;
    cursor: pointer;
    transition: all 0.2s ease;
  }
  .tab-btn:hover {
    background: #e2e8f0;
  }
  .tab-btn.active {
    background: #0f172a;
    color: #ffffff;
    border-color: #0f172a;
  }
  .phase-panel {
    display: none;
    animation: fadeIn 0.25s ease-in-out;
  }
  .phase-panel.active {
    display: block;
  }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(4px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* Deliverable Cards (Reports & Presentations) */
  .doc-card {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 2rem;
    margin-bottom: 2rem;
    background: #ffffff;
    padding: 1.5rem;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.05);
  }
  .doc-card.reverse {
    flex-direction: row-reverse;
  }
  .doc-media {
    flex: 0 0 220px;
    max-width: 220px;
    width: 100%;
  }
  .doc-media img {
    width: 100%;
    height: auto;
    border-radius: 6px;
    border: 1px solid #cbd5e1;
    display: block;
    box-shadow: 0 1px 3px rgba(0,0,0,0.1);
  }
  .doc-info {
    flex: 1;
    min-width: 260px;
  }
  .doc-info h3 {
    margin-top: 0;
    color: #0f172a;
    font-size: 1.25rem;
  }
  .doc-info p {
    color: #475569;
    line-height: 1.7;
    margin-bottom: 1rem;
    font-size: 1.05rem !important;
  }

  /* Action Buttons */
  .btn-group {
    display: flex;
    gap: 0.75rem;
    flex-wrap: wrap;
  }
  .btn-primary {
    background-color: #007bff;
    color: #ffffff !important;
    padding: 8px 18px;
    border-radius: 6px;
    text-decoration: none !important;
    font-weight: 600;
    font-size: 0.9rem;
    display: inline-block;
  }
  .btn-secondary {
    background-color: #6c757d;
    color: #ffffff !important;
    padding: 8px 18px;
    border-radius: 6px;
    text-decoration: none !important;
    font-weight: 600;
    font-size: 0.9rem;
    display: inline-block;
  }
  .btn-success {
    background-color: #28a745;
    color: #ffffff !important;
    padding: 8px 18px;
    border-radius: 6px;
    text-decoration: none !important;
    font-weight: 600;
    font-size: 0.9rem;
    display: inline-block;
  }

  /* Mobile Media Query Adjustments */
  @media (max-width: 768px) {
    .hero-card {
      padding: 1.75rem 1rem;
      margin-bottom: 1.75rem;
    }
    .hero-tagline {
      font-size: 1.2rem;
    }
    .nav-pill {
      font-size: 0.8rem;
      padding: 6px 14px;
    }
    .tab-btn {
      width: 100%;
      text-align: center;
    }
    .doc-card,
    .doc-card.reverse {
      flex-direction: column !important;
      gap: 1.25rem;
      padding: 1.25rem;
    }
    .doc-media {
      flex: 1 1 100%;
      max-width: 100%;
    }
    .doc-info {
      width: 100%;
      min-width: 100%;
    }
    .team-card {
      width: 100%;
      max-width: 280px;
    }
    .btn-group a {
      flex: 1 1 auto;
      text-align: center;
    }
  }
</style>

<!-- Top Hero Header with Integrated Navigation -->
<div class="hero-card">
  <img src="{{ site.baseurl }}/assets/images/cleartype-logo.svg" alt="ClearType Logo" style="width: 260px; max-width: 100%; height: auto; display: block; margin: 0 auto 1rem auto;">
  <p class="hero-tagline">
    Making web content readable for every mind
  </p>
  
  <!-- Navigation Buttons -->
  <div class="nav-pills">
    <a href="#about-the-project" class="nav-pill">About</a>
    <a href="#concept-video" class="nav-pill">Video</a>
    <a href="#meet-the-development-team" class="nav-pill">Team</a>
    <a href="#project-phases" class="nav-pill">Project Phases</a>
  </div>
</div>

## Introduction

<h3 id="about-the-project" style="font-size: 1.5rem; margin-bottom: 1rem;">About the Project</h3>
<p style="font-size: 1.2rem; line-height: 1.85; color: #334155; margin-bottom: 2rem;">
  Standard digital learning materials and web pages use dense layouts, harsh contrast, and rigid typography that cause rapid visual fatigue for dyslexic readers. <strong>ClearType</strong> is an interactive web platform that lets students and teachers preview, test, and toggle dyslexia-friendly formatting in real time through instant visual overlays and live controls.
</p>

<!-- Concept Video Section -->
<h3 id="concept-video" style="font-size: 1.5rem; color: #0f172a; margin-top: 2rem; margin-bottom: 1rem;">Concept Video</h3>

<div style="max-width: 650px; margin: 0 auto 2.5rem auto;">
  <div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; border-radius: 8px; border: 1px solid #cbd5e1; box-shadow: 0 4px 6px rgba(0,0,0,0.1);">
    <iframe src="https://www.youtube.com/embed/fEz7OtF2Vk0" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" allowfullscreen></iframe>
  </div>
</div>

<h3 id="meet-the-development-team" style="text-align: center; margin-top: 2.5rem; margin-bottom: 1.5rem; font-size: 1.5rem;">Meet the development team</h3>

<!-- Team Members Grid -->
<div class="team-grid">

  <!-- Javier C. -->
  <div class="team-card">
    <div class="team-avatar">
      <img src="{{ site.baseurl }}/assets/images/javier-picture.png" alt="Javier C.">
    </div>
    <div style="font-size: 1.15rem; font-weight: bold; margin-bottom: 0.3rem;">Javier C.</div>
    <div style="font-size: 0.9rem; color: #a1a1aa;">Project Website Programmer</div>
  </div>

  <!-- Ervin L. -->
  <div class="team-card">
    <div class="team-avatar">
      <img src="{{ site.baseurl }}/assets/images/ervin-picture.png" alt="Ervin L.">
    </div>
    <div style="font-size: 1.15rem; font-weight: bold; margin-bottom: 0.3rem;">Ervin L.</div>
    <div style="font-size: 0.9rem; color: #a1a1aa;">UI/UX Designer & Prototyper</div>
  </div>

  <!-- Alfred A. -->
  <div class="team-card">
    <div class="team-avatar">
      <img src="{{ site.baseurl }}/assets/images/alfred-picture.png" alt="Alfred A.">
    </div>
    <div style="font-size: 1.15rem; font-weight: bold; margin-bottom: 0.3rem;">Alfred A.</div>
    <div style="font-size: 0.9rem; color: #a1a1aa;">UI/UX Designer</div>
  </div>

</div>

<hr>

<h2 id="project-phases" style="text-align: center; font-size: 1.75rem; margin-top: 2rem;">Project Phases & Deliverables</h2>

<!-- Phase Selector Buttons -->
<div class="phase-tabs">
  <button class="tab-btn active" onclick="openPhase(event, 'phase-1')">Phase 1: Needfinding & POV</button>
  <button class="tab-btn" onclick="openPhase(event, 'phase-2')">Phase 2: Concept & Low-Fi</button>
  <button class="tab-btn" onclick="openPhase(event, 'phase-3')">Phase 3: Medium-Fi</button>
  <button class="tab-btn" onclick="openPhase(event, 'phase-4')">Phase 4: Hi-Fi & Showcase</button>
</div>

<!-- ==================== PHASE 1 ==================== -->
<div id="phase-1" class="phase-panel active">
  <h3 style="margin-bottom: 1.5rem; color: #0f172a;">Phase 1 — Needfinding & Point of View (SPP1 – SPP2)</h3>

  <!-- SPP1 Presentation -->
  <div class="doc-card">
    <div class="doc-media">
      <img src="{{ site.baseurl }}/assets/images/SPP1-Presentation.png" alt="SPP1 Presentation Preview">
    </div>
    <div class="doc-info">
      <h3>SPP1 — Needfinding Presentation</h3>
      <p>Initial presentation establishing problem domain, target group needs, and initial project goals for dyslexic readers.</p>
      <div class="btn-group">
        <a href="{{ site.baseurl }}/assets/presentations/spp1-presentation.pdf" target="_blank" class="btn-primary">PDF Slides</a>
        <a href="{{ site.baseurl }}/assets/presentations/spp1-presentation.pptx" download class="btn-secondary">PowerPoint (.pptx)</a>
      </div>
    </div>
  </div>

  <!-- SPP2 Report -->
  <div class="doc-card reverse">
    <div class="doc-media">
      <img src="{{ site.baseurl }}/assets/images/SPP2-Report.png" alt="SPP2 Report Preview">
    </div>
    <div class="doc-info">
      <h3>SPP2 — Point of View & Experience Prototypes (Report)</h3>
      <p>Comprehensive study on dyslexic reading hurdles, user interviews, and experience prototype insights.</p>
      <div class="btn-group">
        <a href="{{ site.baseurl }}/assets/reports/spp2-needfinding-report.pdf" target="_blank" class="btn-primary">PDF Report</a>
      </div>
    </div>
  </div>

  <!-- SPP2 Presentation -->
  <div class="doc-card">
    <div class="doc-media">
      <img src="{{ site.baseurl }}/assets/images/SPP2-Presentation.png" alt="SPP2 Presentation Preview">
    </div>
    <div class="doc-info">
      <h3>SPP2 — Point of View & Experience Prototypes (Slides)</h3>
      <p>Presentation on empathy mapping, POV statements, and early experience testing with readers.</p>
      <div class="btn-group">
        <a href="{{ site.baseurl }}/assets/presentations/spp2-presentation.pdf" target="_blank" class="btn-primary">PDF Slides</a>
        <a href="{{ site.baseurl }}/assets/presentations/spp2-presentation.pptx" download class="btn-secondary">PowerPoint (.pptx)</a>
      </div>
    </div>
  </div>
</div>

<!-- ==================== PHASE 2 ==================== -->
<div id="phase-2" class="phase-panel">
  <h3 style="margin-bottom: 1.5rem; color: #0f172a;">Phase 2 — Concept Video & Low-Fi Prototyping (SPP4 – SPP5)</h3>

  <!-- SPP4 Presentation -->
  <div class="doc-card">
    <div class="doc-media">
      <img src="{{ site.baseurl }}/assets/images/SPP4-Presentation.png" alt="SPP4 Presentation Preview">
    </div>
    <div class="doc-info">
      <h3>SPP4 — Concept Video Presentation</h3>
      <p>Visual narrative presentation showcasing real-world dyslexia reading hurdles and the ClearType workflow solution.</p>
      <div class="btn-group">
        <a href="{{ site.baseurl }}/assets/presentations/spp4-presentation.pdf" target="_blank" class="btn-primary">PDF Slides</a>
        <a href="{{ site.baseurl }}/assets/presentations/spp4-presentation.pptx" download class="btn-secondary">PowerPoint (.pptx)</a>
      </div>
    </div>
  </div>

  <!-- SPP5 Report -->
  <div class="doc-card reverse">
    <div class="doc-media">
      <img src="{{ site.baseurl }}/assets/images/SPP5-Report.png" alt="SPP5 Report Preview">
    </div>
    <div class="doc-info">
      <h3>SPP5 — Low-Fi Prototyping Report</h3>
      <p>Paper prototype testing observations, task success rates, and user feedback evaluations.</p>
      <div class="btn-group">
        <a href="{{ site.baseurl }}/assets/reports/spp5-low-fi-prototyping-report.pdf" target="_blank" class="btn-primary">PDF Report</a>
      </div>
    </div>
  </div>

  <!-- SPP5 Presentation -->
  <div class="doc-card">
    <div class="doc-media">
      <img src="{{ site.baseurl }}/assets/images/SPP5-Presentation.png" alt="SPP5 Presentation Preview">
    </div>
    <div class="doc-info">
      <h3>SPP5 — Low-Fi Prototyping & Pilot Usability Testing</h3>
      <p>Overview of low-fidelity paper prototype trials, task execution metrics, and usability findings.</p>
      <div class="btn-group">
        <a href="{{ site.baseurl }}/assets/presentations/spp5-presentation.pdf" target="_blank" class="btn-primary">PDF Slides</a>
        <a href="{{ site.baseurl }}/assets/presentations/spp5-presentation.pptx" download class="btn-secondary">PowerPoint (.pptx)</a>
      </div>
    </div>
  </div>

  <!-- Low-Fi Prototype Visual -->
  <h4 style="font-size: 1.3rem; color: #0f172a; margin-top: 2rem; margin-bottom: 1rem;">Low-Fi Paper Prototype</h4>
  <img src="{{ site.baseurl }}/assets/images/low-fi-prototype.png" alt="Low-Fidelity Prototype" style="width: 70%; max-width: 650px; height: auto; border-radius: 8px; border: 1px solid #cbd5e1; margin: 0 auto 2rem auto; display: block;">
</div>

<!-- ==================== PHASE 3 ==================== -->
<div id="phase-3" class="phase-panel">
  <h3 style="margin-bottom: 1.5rem; color: #0f172a;">Phase 3 — Medium-Fidelity Prototype (SPP6)</h3>

  <!-- SPP6 Presentation -->
  <div class="doc-card">
    <div class="doc-media">
      <img src="{{ site.baseurl }}/assets/images/SPP6-thumbnail.png" alt="SPP6 Presentation Preview">
    </div>
    <div class="doc-info">
      <h3>SPP6 — Medium-Fidelity Prototype Presentation</h3>
      <p>Interactive medium-fidelity wireframes demonstration, design task flows, and user interface controls.</p>
      <div class="btn-group">
        <a href="{{ site.baseurl }}/assets/images/SPP6 - Medium-Fi Prototype.pdf" target="_blank" class="btn-primary">PDF Slides</a>
        <a href="https://docs.google.com/presentation/d/1HKmpflg-MJcYEDHc2QgnqKXcO-pOfTodOUJ2YronaHM/edit?slide=id.p#slide=id.p" target="_blank" class="btn-secondary">Google Slides</a>
      </div>
    </div>
  </div>

  <!-- Med-Fi Prototype Action Box -->
  <div class="doc-card reverse">
    <div class="doc-info">
      <h3>Interactive Medium-Fidelity Wireframe (Figma)</h3>
      <p>Test the interactive task flows for Reading View, Clean My Notes, and Teacher Preview directly in Figma.</p>
      <div class="btn-group">
        <a href="https://figma.com/proto/gOqo0Y2JVES3FP581AK846/ClearType-SPP6?node-id=1-8&p=f&t=KIXGTaMVbrXJYDWN-0&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A8" target="_blank" class="btn-primary">Launch Figma Prototype</a>
        <a href="{{ site.baseurl }}/instructions" target="_blank" class="btn-secondary">View Prototype Instructions</a>
      </div>
    </div>
  </div>
</div>

<!-- ==================== PHASE 4 ==================== -->
<div id="phase-4" class="phase-panel">
  <h3 style="margin-bottom: 1.5rem; color: #0f172a;">Phase 4 — Hi-Fi Prototype & Final Showcase (SPP7 – SPP8)</h3>

  <!-- SPP7 Showcase -->
  <div class="doc-card">
    <div class="doc-media">
      <img src="{{ site.baseurl }}/assets/images/pitch-thumbnail.png" alt="SPP7 Pitch Preview">
    </div>
    <div class="doc-info">
      <h3>SPP7 — Poster & Pitch Slide</h3>
      <p>Final showcase featuring our elevator pitch deck and capstone project poster summarizing ClearType.</p>
      <div class="btn-group">
        <a href="{{ site.baseurl }}/assets/images/Pitch-Slide.pdf" target="_blank" class="btn-primary">Pitch Slides (PDF)</a>
        <a href="https://docs.google.com/presentation/d/1u9fn0gHisWA_eYJ8MssCFnWB4gj3TuDNXC7pdkyeBcs/edit?usp=sharing" target="_blank" class="btn-secondary">Pitch Source (.pptx)</a>
        <a href="{{ site.baseurl }}/assets/images/poster.pdf" target="_blank" class="btn-success">Poster (PDF)</a>
      </div>
    </div>
  </div>

  <!-- SPP8 Report -->
  <div class="doc-card reverse">
    <div class="doc-media">
      <img src="{{ site.baseurl }}/assets/images/SPP5-Report.png" alt="SPP8 Report Preview">
    </div>
    <div class="doc-info">
      <h3>SPP8 — Hi-Fi Prototype Report</h3>
      <p>Final technical report covering high-fidelity implementation, heuristic evaluations, and usability testing results.</p>
      <div class="btn-group">
        <a href="{{ site.baseurl }}/assets/reports/spp5-low-fi-prototyping-report.pdf" target="_blank" class="btn-primary">PDF Report</a>
      </div>
    </div>
  </div>

  <!-- SPP8 Presentation -->
  <div class="doc-card">
    <div class="doc-media">
      <img src="{{ site.baseurl }}/assets/images/SPP8-Hi-Fi-Prototype.png" alt="SPP8 presentation image">
    </div>
    <div class="doc-info">
      <h3>SPP8 — Hi-Fi Prototype Presentation</h3>
      <p>Final demonstration slides walking through the working ClearType web application.</p>
      <div class="btn-group">
        <a href="{{ site.baseurl }}/assets/images/SPP8-Hi-Fi-Prototype-Presentation.pdf" target="_blank" class="btn-primary">Presentation (PDF)</a>
        <a href="https://docs.google.com/presentation/d/1bW26e39QWnhevIhOOZBrQoOuna6WNlnXS77tNOwmjEI/edit?usp=sharing" target="_blank" class="btn-secondary">Google Slides</a>
      </div>
    </div>
  </div>

  <!-- Hi-Fi Prototype Action Box -->
  <div class="doc-card reverse">
    <div class="doc-info">
      <h3>Interactive High-Fidelity Web App</h3>
      <p>Launch the live ClearType web application to test real-time dyslexia typography overlays and controls.</p>
      <div class="btn-group">
        <a href="https://tuamor-xd.github.io/HCI-website/index.html" target="_blank" class="btn-success">Launch Hi-Fi Prototype</a>
        <a href="{{ site.baseurl }}/instructions" target="_blank" class="btn-secondary">View Prototype Instructions</a>
      </div>
    </div>
  </div>
</div>

<script>
  function openPhase(evt, phaseId) {
    var panels = document.getElementsByClassName("phase-panel");
    for (var i = 0; i < panels.length; i++) {
      panels[i].classList.remove("active");
    }
    var buttons = document.getElementsByClassName("tab-btn");
    for (var i = 0; i < buttons.length; i++) {
      buttons[i].classList.remove("active");
    }
    document.getElementById(phaseId).classList.add("active");
    evt.currentTarget.classList.add("active");
  }
</script>
