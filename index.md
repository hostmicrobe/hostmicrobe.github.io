---
layout: home
title: Beiting Lab — Infectious Diseases & Computational Biology at PennVet
description: The Beiting Lab at PennVet studies infectious diseases, host immunity, and the microbiome through genomics, microbiology, and One Health collaborations.
---

{% assign carousel_files = site.static_files | where_exp: "file", "file.path contains 'assets/img/carousel/'" %}
{% assign carousel_images = "" | split: "" %}
{% for file in carousel_files %}
  {% assign ext = file.extname | downcase %}
  {% if ext == ".jpg" or ext == ".jpeg" or ext == ".png" or ext == ".webp" %}
    {% assign carousel_images = carousel_images | push: file %}
  {% endif %}
{% endfor %}

<section class="hero hero--carousel" aria-labelledby="hero-heading">
  {% if carousel_images.size > 0 %}
    <div class="hero-carousel" aria-hidden="true">
      {% for img in carousel_images %}
        <img
          class="hero-carousel__slide{% if forloop.first %} is-active{% endif %}"
          {% if forloop.first %}
            src="{{ img.path | relative_url }}"
            fetchpriority="high"
          {% else %}
            data-src="{{ img.path | relative_url }}"
          {% endif %}
          alt=""
          decoding="async"
        />
      {% endfor %}
    </div>
    <div class="hero__scrim" aria-hidden="true"></div>
  {% endif %}

  <div class="container hero__inner">
    <div class="hero__content">
      <h1 id="hero-heading" class="hero__title">Host-microbe interactions and infectious diseases from the lab to the field.</h1>
      <p class="hero__lead">
        We use genomics, single-cell profiling, and microbiology to understand how pathogens and microbiomes shape host immunity, clinical outcomes, and antimicrobial resistance. Based in the <a href="https://www.vet.upenn.edu/research/academic-departments/pathobiology/" target="_blank" rel="noopener noreferrer">Department of Pathobiology</a> at <a href="https://www.vet.upenn.edu/" target="_blank" rel="noopener noreferrer">PennVet</a>, we partner with veterinary, human clinical, and global field teams—and build open-access data platforms and training tools for the broader research community.
      </p>
      <div class="hero__actions">
        <a class="btn btn--light" href="{{ '/research/' | relative_url }}">Explore Our Research</a>
        <a class="btn btn--ghost-light" href="{{ '/publications/' | relative_url }}">Read Our Work</a>
      </div>
    </div>

    {% if carousel_images.size > 1 %}
      <div class="hero-controls" role="region" aria-label="Background photo carousel controls">
        <button type="button" class="hero-controls__btn" id="hero-prev" aria-label="Previous background photo">
          <svg viewBox="0 0 16 16" width="16" height="16" aria-hidden="true"><path d="M10 3L5 8l5 5" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </button>
        <button type="button" class="hero-controls__btn" id="hero-toggle" aria-label="Pause background slideshow" aria-pressed="false">
          <svg class="icon-pause" viewBox="0 0 16 16" width="15" height="15" aria-hidden="true"><path d="M5.5 3.5v9M10.5 3.5v9" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg>
          <svg class="icon-play" viewBox="0 0 16 16" width="15" height="15" aria-hidden="true"><path d="M5 3.5l7.5 4.5L5 12.5v-9Z" fill="currentColor"/></svg>
        </button>
        <button type="button" class="hero-controls__btn" id="hero-next" aria-label="Next background photo">
          <svg viewBox="0 0 16 16" width="16" height="16" aria-hidden="true"><path d="M6 3l5 5-5 5" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </button>
        <span class="hero-controls__counter" id="hero-counter" aria-live="off">1 / {{ carousel_images.size }}</span>
      </div>
    {% endif %}
  </div>
</section>

{% if carousel_images.size > 1 %}
<script>
  (function () {
    var slides = Array.prototype.slice.call(document.querySelectorAll('.hero-carousel__slide'));
    if (slides.length < 2) return;
    var counter = document.getElementById('hero-counter');
    var toggleBtn = document.getElementById('hero-toggle');
    var prevBtn = document.getElementById('hero-prev');
    var nextBtn = document.getElementById('hero-next');
    var current = 0;
    var reduceMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    var paused = reduceMotion;
    var timer = null;

    function hydrate(idx) {
      var img = slides[(idx + slides.length) % slides.length];
      if (img && img.dataset && img.dataset.src && !img.getAttribute('src')) {
        img.setAttribute('src', img.dataset.src);
      }
    }

    function show(idx) {
      slides[current].classList.remove('is-active');
      current = (idx + slides.length) % slides.length;
      hydrate(current);
      hydrate(current + 1);
      slides[current].classList.add('is-active');
      if (counter) counter.textContent = (current + 1) + ' / ' + slides.length;
    }

    function syncToggle() {
      if (!toggleBtn) return;
      toggleBtn.setAttribute('aria-pressed', paused ? 'true' : 'false');
      toggleBtn.setAttribute('aria-label', paused ? 'Play background slideshow' : 'Pause background slideshow');
      toggleBtn.classList.toggle('is-paused', paused);
    }

    function start() {
      stop();
      if (!paused) {
        timer = window.setInterval(function () { show(current + 1); }, 5500);
      }
    }

    function stop() {
      if (timer) { window.clearInterval(timer); timer = null; }
    }

    hydrate(1);
    syncToggle();
    start();

    if (toggleBtn) {
      toggleBtn.addEventListener('click', function () {
        paused = !paused;
        syncToggle();
        if (paused) stop(); else start();
      });
    }
    if (prevBtn) {
      prevBtn.addEventListener('click', function () {
        show(current - 1);
        start();
      });
    }
    if (nextBtn) {
      nextBtn.addEventListener('click', function () {
        show(current + 1);
        start();
      });
    }
  })();
</script>
{% endif %}

<section class="home-section" aria-labelledby="research-heading">
  <div class="container">
    <div class="section-head">
      <h2 id="research-heading">Research Areas</h2>
      <a class="section-head__link" href="{{ '/research/' | relative_url }}">All research areas &rarr;</a>
    </div>

    <div class="card-grid">
      {% for item in site.research %}
        <article class="editorial-card">
          {% if item.image %}
            <a class="editorial-card__media" href="{{ item.url | relative_url }}">
              <img src="{{ item.image | relative_url }}" alt="{{ item.title }}" loading="lazy" decoding="async" />
            </a>
          {% endif %}
          <div class="editorial-card__body">
            <h3 class="editorial-card__title">
              <a href="{{ item.url | relative_url }}">{{ item.title }}</a>
            </h3>
            {% if item.caption %}
              <p class="editorial-card__excerpt">{{ item.caption }}</p>
            {% endif %}
            <a class="editorial-card__cta" href="{{ item.url | relative_url }}">
              Read overview
              <svg viewBox="0 0 16 16" width="14" height="14" aria-hidden="true"><path d="M3 8h10M9 4l4 4-4 4" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"/></svg>
            </a>
          </div>
        </article>
      {% endfor %}
    </div>
  </div>
</section>

<section class="home-section home-section--tinted" aria-labelledby="resources-heading">
  <div class="container">
    <div class="section-head">
      <h2 id="resources-heading">Open Science, Data &amp; Training</h2>
      <div class="section-head__actions">
        <a class="section-head__link" href="{{ '/publications/' | relative_url }}">Browse publications &rarr;</a>
        <div class="resource-controls" role="group" aria-label="Scroll resources">
          <button type="button" class="resource-controls__btn" id="resource-prev" aria-label="Previous resource" disabled>
            <svg viewBox="0 0 16 16" width="16" height="16" aria-hidden="true"><path d="M10 3L5 8l5 5" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"/></svg>
          </button>
          <button type="button" class="resource-controls__btn" id="resource-next" aria-label="Next resource">
            <svg viewBox="0 0 16 16" width="16" height="16" aria-hidden="true"><path d="M6 3l5 5-5 5" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"/></svg>
          </button>
        </div>
      </div>
    </div>

    <div class="resource-list" id="resource-track" tabindex="0" aria-label="Open science, data, and training resources">
      <article class="resource-item">
        <h3>MicrobiomeDB</h3>
        <p>A public discovery platform built with VEuPathDB empowering researchers to integrate, query, and visualize microbiome datasets and clinical metadata across human and animal studies.</p>
        <a class="resource-item__link" href="https://microbiomedb.org/" target="_blank" rel="noopener noreferrer">Visit MicrobiomeDB &rarr;</a>
      </article>

      <article class="resource-item">
        <h3>GutPath</h3>
        <p>An interactive single-cell RNA and protein atlas of over 500,000 intestinal cells mapping epithelial and immune responses across diverse enteric infections.</p>
        <a class="resource-item__link" href="https://gutpath.org/" target="_blank" rel="noopener noreferrer">Explore GutPath &rarr;</a>
      </article>

      <article class="resource-item">
        <h3>DIYtranscriptomics</h3>
        <p>Our open-access semester-long UPenn course teaching wet-lab biologists reproducible RNA-seq analysis, visualization, and data science using R and Bioconductor.</p>
        <a class="resource-item__link" href="https://diytranscriptomics.com/" target="_blank" rel="noopener noreferrer">Explore the course &rarr;</a>
      </article>

      <article class="resource-item">
        <h3>Protocols &amp; Services</h3>
        <p>Open standard operating procedures, sequencing workflows, and genomics resources developed and shared by the lab.</p>
        <a class="resource-item__link" href="https://protocols.hostmicrobe.org/" target="_blank" rel="noopener noreferrer">View protocols &rarr;</a>
      </article>
    </div>
  </div>
</section>

<script>
  (function () {
    var track = document.getElementById('resource-track');
    var prevBtn = document.getElementById('resource-prev');
    var nextBtn = document.getElementById('resource-next');
    if (!track || !prevBtn || !nextBtn) return;

    var reduceMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    function getStep() {
      var firstCard = track.querySelector('.resource-item');
      if (!firstCard) return 320;
      var style = window.getComputedStyle(track);
      var gap = parseFloat(style.columnGap || style.gap) || 24;
      return firstCard.getBoundingClientRect().width + gap;
    }

    function syncButtons() {
      var maxScroll = track.scrollWidth - track.clientWidth;
      prevBtn.disabled = track.scrollLeft <= 2;
      nextBtn.disabled = track.scrollLeft >= maxScroll - 2;
    }

    prevBtn.addEventListener('click', function () {
      track.scrollBy({ left: -getStep(), behavior: reduceMotion ? 'auto' : 'smooth' });
    });

    nextBtn.addEventListener('click', function () {
      track.scrollBy({ left: getStep(), behavior: reduceMotion ? 'auto' : 'smooth' });
    });

    track.addEventListener('scroll', syncButtons, { passive: true });
    window.addEventListener('resize', syncButtons);
    syncButtons();
  })();
</script>

<section class="home-section" aria-labelledby="press-heading">
  <div class="container">
    <div class="section-head">
      <h2 id="press-heading">Recent Press &amp; Outreach</h2>
      <a class="section-head__link" href="{{ '/press/' | relative_url }}">All press &amp; outreach &rarr;</a>
    </div>

    {% assign recent_press = site.projects | sort: "date" | reverse %}
    <div class="card-grid card-grid--three">
      {% for item in recent_press limit: 3 %}
        <article class="editorial-card">
          {% if item.image %}
            <a class="editorial-card__media" href="{{ item.url | relative_url }}">
              <img src="{{ item.image | relative_url }}" alt="{{ item.title }}" loading="lazy" decoding="async" />
            </a>
          {% endif %}
          <div class="editorial-card__body">
            {% if item.date %}
              <time class="editorial-card__meta" datetime="{{ item.date | date_to_xmlschema }}">
                {{ item.date | date: "%B %Y" }}
              </time>
            {% endif %}
            <h3 class="editorial-card__title">
              <a href="{{ item.url | relative_url }}">{{ item.title }}</a>
            </h3>
            {% if item.caption %}
              <p class="editorial-card__excerpt">{{ item.caption }}</p>
            {% endif %}
          </div>
        </article>
      {% endfor %}
    </div>
  </div>
</section>

<section class="home-section home-section--tinted" aria-labelledby="join-heading">
  <div class="container">
    <div class="cta-band">
      <div class="cta-band__copy">
        <h2 id="join-heading">Interested in rotating, joining, or collaborating?</h2>
        <p>
          We welcome inquiries from prospective PhD and VMD/PhD students, postdoctoral fellows, undergraduates, and veterinary or human clinical collaborators at the University of Pennsylvania and beyond.
        </p>
      </div>
      <div class="cta-band__actions">
        <a class="btn btn--primary" href="{{ '/join/' | relative_url }}">Join Us &amp; Contact</a>
      </div>
    </div>
  </div>
</section>
