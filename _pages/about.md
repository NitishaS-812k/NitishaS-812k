---
layout: about
title: about
permalink: /
subtitle: PhD Student in Electrical Engineering at <a href='https://www.wireless.vt.edu/'>Virginia Tech</a>. Alexandria, VA.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info:

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

<style>
  .ns-lens { display: flex; flex-wrap: wrap; align-items: center; gap: 0.5rem 0.75rem; margin: 0.25rem 0 1.25rem; }
  .ns-lens-label { font-size: 0.9rem; color: var(--global-text-color-light); }
  .ns-seg { display: inline-flex; gap: 2px; padding: 3px; border: 1px solid var(--global-divider-color); border-radius: 999px; }
  .ns-seg button { font: inherit; font-size: 0.88rem; border: 0; background: transparent; color: var(--global-text-color-light); border-radius: 999px; padding: 0.3rem 0.85rem; cursor: pointer; }
  .ns-seg button[aria-pressed="true"] { background: var(--global-theme-color); color: var(--global-bg-color); }
  .ns-note { flex-basis: 100%; font-size: 0.88rem; color: var(--global-text-color-light); margin: 0; min-height: 1.3em; }
  .ns-h { font-weight: 600; margin: 1.25rem 0 0.4rem; }
  .ns-chips { display: flex; flex-wrap: wrap; gap: 0.4rem; list-style: none; padding: 0; margin: 0 0 0.25rem; }
  .ns-chips li { font-size: 0.9rem; padding: 0.2rem 0.7rem; border: 1px solid var(--global-divider-color); border-radius: 999px; }
  .ns-sub { font-size: 0.85rem; color: var(--global-text-color-light); margin: 0.6rem 0 0.25rem; }
  .ns-list { padding-left: 1.1rem; margin: 0; }
  .ns-list li { margin-bottom: 0.3rem; }
  [data-area] { transition: opacity 0.25s ease; }
  body.ns-wireless [data-area]:not([data-area~="wireless"]), body.ns-ml [data-area]:not([data-area~="ml"]) { opacity: 0.3; }
  body.ns-wireless .ns-chips li[data-area~="wireless"], body.ns-ml .ns-chips li[data-area~="ml"] { border-color: var(--global-theme-color); color: var(--global-theme-color); }
  .post-header { position: relative; cursor: crosshair; }
  .ns-waves { position: absolute; inset: -1rem -1rem -1rem -1rem; width: calc(100% + 2rem); height: calc(100% + 2rem); pointer-events: none; }
  .ns-hint { font-size: 0.78rem; color: var(--global-text-color-light); margin: 0.25rem 0 0; }
  @media (prefers-reduced-motion: reduce) { [data-area] { transition: none; } }
</style>

<p>I'm a PhD student at Virginia Tech, advised by <a href="https://www.wireless.vt.edu/">Prof. Walid Saad</a>. My work sits between wireless communications and machine learning. I'm looking for research internships in wireless and AI for summer 2027.</p>

<div class="ns-lens" role="group" aria-label="Choose what to highlight">
  <span class="ns-lens-label">Highlight</span>
  <div class="ns-seg" id="ns-lens">
    <button type="button" data-lens="all" aria-pressed="true">Everything</button>
    <button type="button" data-lens="wireless" aria-pressed="false">Wireless</button>
    <button type="button" data-lens="ml" aria-pressed="false">Machine learning</button>
  </div>
  <p class="ns-note" id="ns-note" aria-live="polite"></p>
</div>

<p class="ns-h">Research interests</p>
<ul class="ns-chips">
  <li data-area="wireless ml">AI-native wireless networks</li>
  <li data-area="wireless ml">Semantic communication</li>
  <li data-area="ml">Causal inference and causal ML</li>
  <li data-area="ml">Multimodal perception</li>
  <li data-area="wireless ml">Remote inference</li>
  <li data-area="wireless ml">Physical AI over wireless</li>
  <li data-area="wireless">Radio resource allocation and QoS for 5G/6G</li>
</ul>

<p class="ns-h">What I work with</p>
<p class="ns-sub">Wireless</p>
<ul class="ns-chips">
  <li data-area="wireless">5G NR</li>
  <li data-area="wireless">OpenAirInterface (5G testbed)</li>
  <li data-area="wireless">NVIDIA Sionna (ray tracing)</li>
  <li data-area="wireless">Radio resource allocation</li>
  <li data-area="wireless">mmWave channel measurement and modeling</li>
  <li data-area="wireless">MATLAB</li>
</ul>
<p class="ns-sub">Machine learning</p>
<ul class="ns-chips">
  <li data-area="ml">Transformers</li>
  <li data-area="ml">3D object detection (BEVFusion)</li>
  <li data-area="ml">Training and fine-tuning VLA models</li>
  <li data-area="ml">Neurosymbolic and energy-based models</li>
  <li data-area="ml">Causal inference</li>
  <li data-area="ml">PyTorch</li>
</ul>
<p class="ns-sub">Simulation and tools</p>
<ul class="ns-chips">
  <li data-area="wireless ml">CARLA</li>
  <li data-area="wireless ml">Python</li>
  <li data-area="wireless">C/C++</li>
  <li data-area="wireless ml">Git</li>
</ul>

<p class="ns-h">Experience</p>
<ul class="ns-list">
  <li data-area="wireless ml"><strong>InterDigital</strong>, New York, NY. 6G Wireless and AI Research Intern (Summer 2026): QoS for physical AI based on the causal effect of network conditions on robot actions; an OpenAirInterface 5G and CARLA testbed for closed-loop experiments.</li>
  <li data-area="wireless ml"><strong>InterDigital</strong>, New York, NY. 6G Wireless and AI Research Intern (Summer 2025): information value metrics and world models for multimodal physical AI inference in 6G.</li>
  <li data-area="wireless ml"><strong>Virginia Tech</strong>, Alexandria, VA. PhD Researcher, Wireless@VT (2023 to present).</li>
  <li data-area="wireless"><strong>Qualcomm</strong>, Hyderabad, India. Associate Software Engineer, Modem Systems (2022 to 2023): 5G/LTE modem protocol debugging and Python automation.</li>
</ul>

<p class="ns-h">Education</p>
<ul class="ns-list">
  <li>Ph.D., Electrical Engineering, Virginia Tech (expected 2028)</li>
  <li>M.S., Electrical Engineering, Virginia Tech (2026)</li>
  <li>B.Tech., Electronics and Communication Engineering, National Institute of Technology Durgapur (2022)</li>
</ul>

<p class="ns-h">Service</p>
<p>Reviewed for IEEE GLOBECOM, IEEE VTC, IEEE CCNC, and IEEE journals.</p>

<p class="ns-h">Outside the lab</p>
<p>I've visited 12 countries and lived in 3, and during breaks I travel to cities and countries I haven't been to yet. I'm learning languages on Duolingo, I like reading about how the universe works, and I'm a Pokémon fan.</p>

<script>
  (function () {
    /* Highlight switch */
    var notes = {
      all: "",
      wireless: "Wireless: 5G NR testbeds, radio resource allocation, mmWave channel modeling and semantic communication.",
      ml: "Machine learning: causal inference, multimodal perception, transformers and VLA models.",
    };
    var btns = document.querySelectorAll("#ns-lens button");
    function setLens(name, fromHash) {
      if (!Object.prototype.hasOwnProperty.call(notes, name)) name = "all";
      document.body.classList.remove("ns-wireless", "ns-ml");
      if (name !== "all") document.body.classList.add("ns-" + name);
      btns.forEach(function (b) { b.setAttribute("aria-pressed", String(b.dataset.lens === name)); });
      document.getElementById("ns-note").textContent = notes[name];
      if (!fromHash) history.replaceState(null, "", name === "all" ? location.pathname + location.search : "#" + name);
    }
    btns.forEach(function (b) { b.addEventListener("click", function () { setLens(b.dataset.lens); }); });
    setLens(location.hash.slice(1), true);
    window.addEventListener("hashchange", function () { setLens(location.hash.slice(1), true); });

    /* Signal: wavefronts spread from wherever the header is clicked */
    var header = document.querySelector(".post-header");
    if (!header) return;
    var cv = document.createElement("canvas");
    cv.className = "ns-waves";
    cv.setAttribute("aria-hidden", "true");
    header.insertBefore(cv, header.firstChild);
    var hint = document.createElement("p");
    hint.className = "ns-hint";
    hint.textContent = "Click up here to send a signal.";
    header.appendChild(hint);
    var ctx = cv.getContext("2d"), waves = [], W = 0, H = 0, running = false;
    var reduce = window.matchMedia && matchMedia("(prefers-reduced-motion: reduce)").matches;
    function resize() {
      var dpr = Math.min(window.devicePixelRatio || 1, 2);
      W = cv.clientWidth; H = cv.clientHeight;
      cv.width = W * dpr; cv.height = H * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }
    function color() {
      return getComputedStyle(document.documentElement).getPropertyValue("--global-theme-color").trim() || "#b509ac";
    }
    function draw(now) {
      ctx.clearRect(0, 0, W, H);
      var maxR = Math.hypot(W, H) * 0.6, col = color();
      waves = waves.filter(function (w) { return ((now - w.t0) / 1000) * 240 < maxR; });
      waves.forEach(function (w) {
        var r = ((now - w.t0) / 1000) * 240;
        if (r <= 0) return;
        ctx.beginPath();
        ctx.arc(w.x, w.y, r, 0, Math.PI * 2);
        ctx.strokeStyle = col;
        ctx.globalAlpha = Math.max(0, 0.5 * (1 - r / maxR));
        ctx.lineWidth = 1.5;
        ctx.stroke();
      });
      ctx.globalAlpha = 1;
    }
    function loop(now) {
      draw(now);
      if (waves.length) requestAnimationFrame(loop);
      else { running = false; ctx.clearRect(0, 0, W, H); }
    }
    function emit(x, y) {
      var t = performance.now();
      for (var i = 0; i < 3; i++) waves.push({ x: x, y: y, t0: t + i * 180 });
      if (reduce) { draw(t + 800); return; }
      if (!running) { running = true; requestAnimationFrame(loop); }
    }
    header.addEventListener("click", function (e) {
      if (e.target.closest("a, button")) return;
      var r = cv.getBoundingClientRect();
      emit(e.clientX - r.left, e.clientY - r.top);
      hint.style.visibility = "hidden";
    });
    window.addEventListener("resize", resize);
    resize();
    setTimeout(function () { emit(24, cv.clientHeight / 2); }, 400);
  })();
</script>
