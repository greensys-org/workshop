---
layout: about
title: Home
permalink: /
nav_order: 1
social: true
carousels:
  - images:
      - image: /assets/img/rabat-hassan-tower.jpg
        attribution: UmaimaJM, CC BY-SA 4.0 <https://creativecommons.org/licenses/by-sa/4.0>, via Wikimedia Commons
      - image: /assets/img/rabat-kasbah-udayas.jpg
        attribution: P. Hughes, CC BY 4.0 <https://creativecommons.org/licenses/by/4.0>, via Wikimedia Commons
      - image: /assets/img/rabat-mausoleum.jpg
        attribution: IssamBarhoumi, CC BY-SA 4.0 <https://creativecommons.org/licenses/by-sa/4.0>, via Wikimedia Commons
      - image: /assets/img/rabat-bou-regreg.jpg
        attribution: Captain Raju, CC0, via Wikimedia Commons
---

{% include carousel.html height="50" unit="%" duration="7" number="1" %}

<div class="container-fluid text-center my-5">
    <div class="row mb-2 align-items-center d">
        <div class="col d-none d-md-block">
            <i class="fa-solid fa-people-roof fa-2xl" style="color: #5EBC67;"></i>
        </div>
        <div class="col d-none d-md-block">
            <i class="fa-regular fa-calendar-days fa-2xl" style="color: #5EBC67;"></i>
        </div>
        <div class="col d-none d-md-block">
            <i class="fa-solid fa-map-location-dot fa-2xl" style="color: #5EBC67;"></i>
        </div>
        <div class="col d-none d-md-block">
            <i class="fa-solid fa-hourglass-half fa-2xl" style="color: #5EBC67;"></i>
        </div>
    </div>
    <div class="row align-items-center">
        <div class="col-12 col-md-3">
            <strong>Co-located with:</strong> <br> <a href="https://2027.eurosys.org/">EuroSys 2027</a>
        </div>
        <div class="col-12 col-md-3">
            <strong>Date:</strong> <br> April 19-22, 2027
        </div>
        <div class="col-12 col-md-3">
            <strong>Location:</strong> <br> Rabat, Morocco
        </div>
        <div class="col-12 col-md-3">
            <strong>Submission:</strong> <br> 14th February 2027
        </div>
    </div>
</div>

<style>
  .home-overview {
    margin-top: 2rem;
    align-items: flex-start;
  }

  .home-main-column {
    flex: 0 0 70%;
    max-width: 70%;
  }

  .home-news-column {
    flex: 0 0 30%;
    max-width: 30%;
  }

  .home-news-panel {
    background: #f7fbf7;
    border: 1px solid #d7e6d9;
    border-radius: 16px;
    padding: 1rem;
    box-shadow: 0 10px 25px rgba(21, 73, 32, 0.08);
  }

  .home-news-panel h3 {
    margin-bottom: 0.25rem;
    font-size: 1.2rem;
  }

  .home-news-scroll {
    max-height: 22rem;
    overflow-y: auto;
    padding-right: 0.3rem;
  }

  .home-news-item {
    padding: 0.75rem 0;
    border-top: 1px solid #dfe9e0;
  }

  .home-news-item:first-child {
    border-top: 0;
    padding-top: 0.25rem;
  }

  .home-news-date {
    display: inline-block;
    margin-bottom: 0.25rem;
    font-size: 0.82rem;
    font-weight: 600;
    color: #2f6f3e;
  }

  .home-news-item p {
    margin-bottom: 0;
    font-size: 0.95rem;
    line-height: 1.45;
  }

  @media (max-width: 767.98px) {
    .home-main-column,
    .home-news-column {
      flex: 0 0 100%;
      max-width: 100%;
    }

    .home-news-panel {
      margin-top: 1.5rem;
    }

    .home-news-scroll {
      max-height: none;
    }
  }
</style>

<div class="row home-overview">
  <div class="col-12 home-main-column">
    <p>
      The GreenSys workshop, colocated with <a href="https://2027.eurosys.org/">EuroSys 2027</a>, aims to foster dialogue between systems and Artificial Intelligence (AI) researchers to identify solutions to key sustainability challenges in AI, ensuring a more sustainable future for AI development and deployment.
    </p>

    <p>
      The rapid expansion of Machine Learning (ML) and AI applications has brought significant sustainability challenges. AI data centers now draw power at the scale of small cities, increasing the energy, water, and carbon footprint of computing and placing new demands on electricity grids.
    </p>

    <p>
      Making AI sustainable requires efficiency at every layer, from hardware–software co-design and energy-aware software engineering to power- and carbon-aware workload management, dynamic inference orchestration, and energy-efficient AIOps, across the cloud and the edge. It also requires rethinking how AI data centers interact with the energy system: grid-interactive facilities, flexible AI workloads that participate in demand response, and tighter integration of renewable generation and energy storage. Solutions must be data-driven and incorporate cross-layer optimization across models, hardware, software stacks, and energy sources throughout the AI lifecycle.
    </p>

    <p><strong>GreenSys 2027 will feature:</strong></p>

    <ol>
      <li><strong>Invited Talks:</strong> Presentations from leading industry practitioners and academic researchers.</li>
      <li><strong>Workshop Proceedings:</strong> Presentations of accepted papers from the workshop.</li>
      <li><strong>Lightning Talks:</strong> Short presentations showcasing emerging ideas, provocative visions, or lessons learned from practice.</li>
    </ol>

    <p>
      Join us at GreenSys in Rabat to contribute to the conversation and drive innovation towards a greener AI future.
    </p>
  </div>

  <div class="col-12 home-news-column">
    <aside class="home-news-panel">
      <h3>Latest News</h3>
      <p class="text-muted">Recent workshop updates</p>
      <div class="home-news-scroll">
        <div class="home-news-item">
          <span class="home-news-date">December 3, 2026</span>
          <p>The GreenSys 2027 website is live. GreenSys returns for its 3rd edition, co-located with <a href="https://2027.eurosys.org/">EuroSys 2027</a> in Rabat, Morocco. The paper submission deadline is 14th February 2027; see the <a href="{{ '/call-for-papers/' | relative_url }}">Call for Papers</a>.</p>
        </div>
        <div class="home-news-item">
          <span class="home-news-date">April 27, 2026</span>
          <p>GreenSys 2026 took place in Edinburgh. The program and talks are available in the <a href="{{ '/2026/' | relative_url }}">2026 archive</a>.</p>
        </div>
      </div>
    </aside>
  </div>
</div>
