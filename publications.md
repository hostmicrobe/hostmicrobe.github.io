---
layout: page
title: Publications
wide: true
description: >
  Peer-reviewed publications and preprints from the Beiting Lab at PennVet.
---

<script defer src="https://d1bxh8uas1mnw7.cloudfront.net/assets/embed.js"></script>
<script defer src="https://badge.dimensions.ai/badge.js" charset="utf-8"></script>

{% assign total_pubs = 0 %}
{% assign featured_count = 0 %}
{% for group in site.data.publications %}
  {% assign total_pubs = total_pubs | plus: group.items.size %}
  {% for pub in group.items %}
    {% if pub.featured %}
      {% assign featured_count = featured_count | plus: 1 %}
    {% endif %}
  {% endfor %}
{% endfor %}

{% if featured_count > 0 %}
<section class="featured-pubs" aria-labelledby="selected-pubs-heading">
  <div class="section-head">
    <h2 id="selected-pubs-heading">Selected Publications</h2>
    <a class="section-head__link" href="#all-publications">Browse all {{ total_pubs }} publications &darr;</a>
  </div>

  <div class="featured-pubs__grid">
    {% for group in site.data.publications %}
      {% for pub in group.items %}
        {% if pub.featured %}
          {% assign first_author = pub.authors | split: "," | first | remove: "*" | strip %}
          {% assign pub_link = pub.url %}
          {% for lnk in pub.links %}
            {% if lnk.label == 'PDF' and lnk.url contains '/pubs/' %}
              {% assign pub_link = lnk.url %}
            {% endif %}
          {% endfor %}
          {% assign pub_link_ext = false %}
          {% if pub_link contains 'http://' or pub_link contains 'https://' %}
            {% assign pub_link_ext = true %}
          {% endif %}
          <article class="featured-pub-card">
            {% if pub.cover %}
              <div class="featured-pub-card__cover">
                <img src="{{ pub.cover | relative_url }}" alt="" loading="lazy" decoding="async" />
              </div>
            {% endif %}

            <div class="featured-pub-card__body">
              <div class="featured-pub-card__meta">
                <span class="featured-pub-card__year">{{ group.year }}</span>
                {% if pub.journal %}
                  <span class="featured-pub-card__sep" aria-hidden="true">&middot;</span>
                  <span class="featured-pub-card__journal">{{ pub.journal | split: "." | first }}</span>
                {% endif %}
              </div>

              <h3 class="featured-pub-card__title">
                {% if pub_link %}
                  <a
                    href="{% if pub_link_ext %}{{ pub_link }}{% else %}{{ pub_link | relative_url }}{% endif %}"
                    target="_blank"
                    rel="noopener noreferrer"
                  >{{ pub.title }}</a>
                {% else %}
                  {{ pub.title }}
                {% endif %}
              </h3>

              {% if pub.summary %}
                <p class="featured-pub-card__summary">{{ pub.summary }}</p>
              {% endif %}

              <div class="featured-pub-card__footer">
                {% if first_author != "" %}
                  <span class="featured-pub-card__author">{{ first_author }} et al.</span>
                {% endif %}
                <div class="featured-pub-card__actions">
                  {% for lnk in pub.links %}
                    {% assign is_ext = false %}
                    {% if lnk.url contains 'http://' or lnk.url contains 'https://' %}
                      {% assign is_ext = true %}
                    {% endif %}
                    <a
                      class="pub-pill{% if lnk.label == 'PDF' %} pub-pill--primary{% endif %}"
                      href="{% if is_ext %}{{ lnk.url }}{% else %}{{ lnk.url | relative_url }}{% endif %}"
                      target="_blank"
                      rel="noopener noreferrer"
                    >{{ lnk.label }}</a>
                  {% endfor %}
                  {% if pub.doi %}
                    <a
                      class="pub-pill"
                      href="https://doi.org/{{ pub.doi }}"
                      target="_blank"
                      rel="noopener noreferrer"
                    >DOI</a>
                  {% endif %}
                </div>
              </div>
            </div>
          </article>
        {% endif %}
      {% endfor %}
    {% endfor %}
  </div>
</section>
{% endif %}

<h2 id="all-publications" class="pub-archive-heading">All Publications</h2>

<div class="pub-toolbar">
  <div class="pub-search-row">
    <div class="pub-search">
      <label class="sr-only" for="pub-search-input">Filter publications by title, author, journal, or year</label>
      <svg class="pub-search__icon" viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
        <circle cx="11" cy="11" r="7" fill="none" stroke="currentColor" stroke-width="1.75"/>
        <path d="M20 20l-3.8-3.8" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round"/>
      </svg>
      <input
        id="pub-search-input"
        class="pub-search__input"
        type="search"
        placeholder="Filter by title, author, pathogen, journal, or year…"
        autocomplete="off"
      />
    </div>

    <div class="pub-toolbar__meta">
      <span id="pub-count" class="pub-count" aria-live="polite">{{ total_pubs }} publications</span>
      <a
        class="pub-scholar-link"
        href="https://scholar.google.com/citations?user=Ii2Dh48AAAAJ"
        target="_blank"
        rel="noopener noreferrer"
      >
        Google Scholar
        <svg viewBox="0 0 16 16" width="13" height="13" aria-hidden="true"><path d="M6 3h7v7M13 3L6 10M3 6v7h7" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>
      </a>
    </div>
  </div>

  <nav class="pub-years" aria-label="Jump to publication year">
    {% for group in site.data.publications %}
      <a class="pub-years__link" href="#pub-{{ group.year | slugify }}">
        {{ group.year }}
        <span class="pub-years__count">{{ group.items.size }}</span>
      </a>
    {% endfor %}
  </nav>
</div>

<div id="pub-empty" class="pub-empty" hidden>
  <p>No publications matched your filter.</p>
  <button type="button" id="pub-reset" class="btn btn--outline">Clear filter</button>
</div>

<div id="pub-list" class="pub-list">
  {% for group in site.data.publications %}
    <section class="pub-year-section" id="pub-{{ group.year | slugify }}" aria-labelledby="heading-{{ group.year | slugify }}">
      <h2 id="heading-{{ group.year | slugify }}" class="pub-year-section__heading">
        {{ group.year }}
        <span class="pub-year-section__count">{{ group.items.size }}</span>
      </h2>

      <div class="pub-year-section__items">
        {% for pub in group.items %}
          {% capture search_blob %}{{ group.year }} {{ pub.title }} {{ pub.authors }} {{ pub.journal }}{% endcapture %}
          {% assign pub_link = pub.url %}
          {% for lnk in pub.links %}
            {% if lnk.label == 'PDF' and lnk.url contains '/pubs/' %}
              {% assign pub_link = lnk.url %}
            {% endif %}
          {% endfor %}
          {% assign pub_link_ext = false %}
          {% if pub_link contains 'http://' or pub_link contains 'https://' %}
            {% assign pub_link_ext = true %}
          {% endif %}
          <article class="pub-entry" data-search="{{ search_blob | downcase | escape }}">
            <div class="pub-entry__main">
              <h3 class="pub-entry__title">
                {% if pub_link %}
                  <a
                    href="{% if pub_link_ext %}{{ pub_link }}{% else %}{{ pub_link | relative_url }}{% endif %}"
                    target="_blank"
                    rel="noopener noreferrer"
                  >{{ pub.title }}</a>
                {% else %}
                  {{ pub.title }}
                {% endif %}
              </h3>

              {% if pub.authors %}
                <p class="pub-entry__authors">{{ pub.authors }}</p>
              {% endif %}

              {% if pub.journal %}
                <p class="pub-entry__journal">{{ pub.journal }}</p>
              {% endif %}

              {% if pub.links or pub.doi %}
                <div class="pub-entry__actions">
                  {% for lnk in pub.links %}
                    {% assign is_ext = false %}
                    {% if lnk.url contains 'http://' or lnk.url contains 'https://' %}
                      {% assign is_ext = true %}
                    {% endif %}
                    <a
                      class="pub-pill{% if lnk.label == 'PDF' %} pub-pill--primary{% endif %}"
                      href="{% if is_ext %}{{ lnk.url }}{% else %}{{ lnk.url | relative_url }}{% endif %}"
                      target="_blank"
                      rel="noopener noreferrer"
                    >{{ lnk.label }}</a>
                  {% endfor %}
                  {% if pub.doi %}
                    <a
                      class="pub-pill"
                      href="https://doi.org/{{ pub.doi }}"
                      target="_blank"
                      rel="noopener noreferrer"
                    >DOI</a>
                  {% endif %}
                </div>
              {% endif %}
            </div>

            {% if pub.doi %}
              <div class="pub-entry__badges" aria-label="Article metrics">
                <div
                  class="__dimensions_badge_embed__"
                  data-doi="{{ pub.doi }}"
                  data-style="small_circle"
                ></div>
                <div
                  class="altmetric-embed"
                  data-badge-popover="left"
                  data-badge-type="donut"
                  data-doi="{{ pub.doi }}"
                  data-hide-no-mentions="true"
                ></div>
              </div>
            {% endif %}
          </article>
        {% endfor %}
      </div>
    </section>
  {% endfor %}
</div>

<script>
  (function () {
    var input = document.getElementById('pub-search-input');
    var countEl = document.getElementById('pub-count');
    var emptyEl = document.getElementById('pub-empty');
    var resetBtn = document.getElementById('pub-reset');
    var sections = Array.prototype.slice.call(document.querySelectorAll('.pub-year-section'));
    var entries = Array.prototype.slice.call(document.querySelectorAll('.pub-entry'));
    var total = entries.length;

    function applyFilter() {
      var q = (input.value || '').trim().toLowerCase();
      var tokens = q ? q.split(/\s+/) : [];
      var visible = 0;

      sections.forEach(function (sec) {
        var secEntries = Array.prototype.slice.call(sec.querySelectorAll('.pub-entry'));
        var secVisible = 0;
        secEntries.forEach(function (entry) {
          var hay = entry.getAttribute('data-search') || '';
          var match = tokens.every(function (t) { return hay.indexOf(t) !== -1; });
          entry.hidden = !match;
          if (match) {
            secVisible++;
            visible++;
          }
        });
        sec.hidden = secVisible === 0;
      });

      if (countEl) {
        countEl.textContent = q
          ? 'Showing ' + visible + ' of ' + total + ' publications'
          : total + ' publications';
      }
      if (emptyEl) {
        emptyEl.hidden = visible > 0;
      }
    }

    if (input) {
      input.addEventListener('input', applyFilter);
    }
    if (resetBtn && input) {
      resetBtn.addEventListener('click', function () {
        input.value = '';
        applyFilter();
        input.focus();
      });
    }
  })();
</script>
