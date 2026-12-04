<style>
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
</style>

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

  <!-- SPP8 Report (Note: Update thumbnail/PDF paths when uploaded) -->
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
    // Hide all phase panels
    var panels = document.getElementsByClassName("phase-panel");
    for (var i = 0; i < panels.length; i++) {
      panels[i].classList.remove("active");
    }
    // Remove active state from all buttons
    var buttons = document.getElementsByClassName("tab-btn");
    for (var i = 0; i < buttons.length; i++) {
      buttons[i].classList.remove("active");
    }
    // Show selected panel and highlight clicked button
    document.getElementById(phaseId).classList.add("active");
    evt.currentTarget.classList.add("active");
  }
</script>
