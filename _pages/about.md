---
layout: default
permalink: /
author_profile: false
redirect_from:
  - /about/
  - /about.html
---
<main id="main" class="ugo-home">
<section class="ugo-hero">
  <div><p class="ugo-kicker">AI RESEARCHER · ENGINEER · LECTURER · ENTREPRENEUR</p>
  <h1>Dr Ugochukwu Akpudo</h1>
  <h2>Making AI interpretable, reliable and useful.</h2>
  <p class="ugo-lead">I develop trustworthy AI and intelligent engineering solutions, connecting research with real-world applications through education and enterprise.</p>
  <p class="ugo-muted">Brisbane, Australia · PhD, Artificial Intelligence</p>
  <div class="ugo-actions"><a class="ugo-btn primary" href="{{ '/publications/' | relative_url }}">Explore research</a><a class="ugo-btn" href="{{ '/cv/' | relative_url }}">View CV</a><a class="ugo-btn" href="#enterprise">Explore Enterprise</a><a class="ugo-btn primary" href="#collaboration">
  Let's Collaborate
</a></div></div>
  <img class="ugo-portrait" src="{{ '/images/bw_photo.jpg' | relative_url }}" alt="Dr Ugochukwu Akpudo" width="300" height="300" fetchpriority="high">


</section>
<section class="ugo-proof" aria-label="Career highlights"><div><strong>40+</strong><span>Publications</span></div><div><strong>14</strong><span>H-index</span></div><div><strong>IEEE TPAMI</strong><span>Publication Excellence</span></div></section>



<section class="ugo-section"><p class="ugo-kicker">EXPERTISE</p><h2>Research meets application</h2><div class="ugo-grid">
<article><h3>Trustworthy AI</h3><p>Explainable machine learning, computer vision and robust concept-based explanations.</p></article>
<article><h3>Intelligent Engineering</h3><p>Predictive maintenance, sensor fusion, diagnostics and reliability engineering.</p></article>
<article><h3>Higher Education</h3><p>Research-led teaching and applied engineering education.</p></article></div></section>
<section class="ugo-section"><p class="ugo-kicker">SELECTED WORK</p><h2>Research and projects</h2><div class="ugo-grid two">
<article><img src="{{ '/images/concept_graphical.png' | relative_url }}" alt="Concept-based visual explanation framework" loading="lazy"><p class="ugo-kicker">IEEE TPAMI · 2025</p><h3>CoPISan</h3><p>Contrastive concept retrieval and sanity checks for CNN explanations.</p><a href="{{ '/publication/2025-09-05-CoPISan' | relative_url }}">View research</a></article>
<article><img src="{{ '/images/solenoid_raw.png' | relative_url }}" alt="Solenoid pump monitoring equipment" loading="lazy"><p class="ugo-kicker">APPLIED ENGINEERING</p><h3>Intelligent condition monitoring</h3><p>Sensor-driven fault diagnosis and prognostics for industrial systems.</p><a href="{{ '/portfolio/' | relative_url }}">Explore projects</a></article></div></section>
<section class="ugo-section" id="enterprise" aria-labelledby="enterprise-heading">
  <p class="ugo-kicker">ENTREPRENEURSHIP &amp; COMMUNITY IMPACT</p>
  <h2 id="enterprise-heading">Expertise beyond academia</h2>
  <div class="ugo-enterprise">
    <div class="ugo-enterprise-copy">
      <p class="ugo-kicker">MANAGING DIRECTOR · OJIUGO</p>
      <h3>Turning knowledge into practical impact.</h3>
      <p>Alongside my academic work, I manage Ojiugo, bringing technology, creativity, care and sustainability together to support people, businesses and communities.</p>
      <ul class="ugo-enterprise-services" aria-label="Ojiugo services">
        <li><a href="https://ojiugo.com.au/consulting/">AI &amp; engineering consulting</a></li>
        <li><a href="https://ojiugo.com.au/web-design/">Web design</a></li>
        <li><a href="https://ojiugo.com.au/media/">Media productions</a></li>
        <li><a href="https://ojiugo.com.au/home-care/">Home care</a></li>
        <li><a href="https://ojiugo.com.au/sustainability/">Solar recovery &amp; sustainability</a></li>
      </ul>
      <p>Our solar recovery initiative aims to extend the useful life of suitable solar panels and improve access to sustainable energy in underserved African communities.</p>
      <div class="ugo-actions">
        <a class="ugo-btn primary" href="https://ojiugo.com.au/" target="_blank" rel="noopener noreferrer">Explore Ojiugo ↗</a><a class="ugo-btn" href="#collaboration">Discuss a collaboration</a>
      </div>
    </div>
    <figure class="ugo-enterprise-image">
      <a href="https://ojiugo.com.au/sustainability/">
        <img src="https://ojiugo.com.au/assets/ojiugo/images/stock-solar.webp" alt="Concept illustration of solar panel recovery and clean energy access in Africa" width="1448" height="1086" loading="lazy" decoding="async">
      </a>
      <!-- <figcaption>Illustration of Ojiugo’s intended solar reuse initiative.</figcaption> -->
    </figure>
  </div>
</section>



<!-- <section class="ugo-section ugo-contact"><div><h2>Work with me</h2><p>Research collaborations, academic and industry opportunities, and enterprise partnerships.</p></div><a class="ugo-btn primary" href="{{ '/contact/' | relative_url }}">Get in touch</a></section> -->

<section id="collaboration"
         class="ugo-section"
         style="scroll-margin-top:80px;">

  <p class="ugo-kicker">LET'S COLLABORATE</p>

  <h2>Turn ideas into meaningful outcomes.</h2>

  <p class="ugo-muted">
    Explore opportunities for research collaboration,
    industry partnerships, AI and engineering innovation,
    consulting and professional development.
  </p>

  <p><a class="ugo-btn primary" href="{{ '/contact/' | relative_url }}">Get in touch</a> or schedule a complimentary 15-minute introductory call below.</p>

  <div class="calendly-inline-widget"
       data-url="https://calendly.com/akpudougo/"
       data-resize="true"
       style="width:100%; height:750px;">
  </div>

  <script
    src="https://assets.calendly.com/assets/external/widget.js"
    type="text/javascript"
    async>
  </script>

</section>


</main>

<style>
  #enterprise { scroll-margin-top: 5rem; }
  #enterprise .ugo-enterprise {
    display: grid;
    grid-template-columns: minmax(0, 1.3fr) minmax(0, 1fr);
    overflow: hidden;
    border: 1px solid var(--ugo-line, #35445a);
    border-radius: 14px;
    background: var(--ugo-surface, #182335);
  }
  #enterprise .ugo-enterprise-copy { padding: clamp(20px, 3vw, 32px); min-width: 0; }
  #enterprise .ugo-enterprise-copy h3 { font-size: 1.45rem; line-height: 1.3; margin: 8px 0 14px; }
  #enterprise .ugo-enterprise-copy p:not(.ugo-kicker) { color: var(--ugo-muted, #b8c7db); font-size: .96rem; }
  #enterprise .ugo-enterprise-services {
    display: flex; flex-wrap: wrap; gap: 7px; list-style: none;
    padding: 0; margin: 18px 0;
  }
  #enterprise .ugo-enterprise-services li { margin: 0; }
  #enterprise .ugo-enterprise-services a {
    display: inline-block; border: 1px solid var(--ugo-line, #35445a);
    color: var(--ugo-ink, #f1f5f9); text-decoration: none;
    border-radius: 5px; padding: 4px 9px; font-size: .8rem;
  }
  #enterprise .ugo-enterprise-services a:hover { border-color: var(--ugo-accent, #93c5fd); }
  #enterprise .ugo-enterprise-image {
    padding: 0; margin: 0; display: flex; flex-direction: column;
    background: var(--ugo-bg, #101827); min-width: 0;
  }
  #enterprise .ugo-enterprise-image a { display: block; flex: 1; min-height: 230px; }
  #enterprise .ugo-enterprise-image img {
    width: 100%; height: 100%; display: block; object-fit: cover; margin: 0;
  }
  #enterprise .ugo-enterprise-image figcaption {
    color: var(--ugo-muted, #b8c7db); padding: 8px 12px; font-size: .73rem;
  }
  @media (max-width: 720px) {
    #enterprise .ugo-enterprise { grid-template-columns: 1fr; }
    #enterprise .ugo-enterprise-image a { min-height: 0; }
    #enterprise .ugo-enterprise-image img { height: auto; aspect-ratio: 4 / 3; }
  }
</style>


