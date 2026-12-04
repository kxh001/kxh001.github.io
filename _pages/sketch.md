---
layout: sketch
permalink: /sketch/
title: Sketch
nav: true
nav_order: 3
description: Sketches, portraits, and characters.
---

<div class="sketch-featured">
  <section aria-labelledby="latest-sketch">
    <h2 id="latest-sketch">Latest</h2>
    <figure class="sketch-work">
      <a class="sketch-frame sketch-frame-rotated" href="{{ '/assets/img/sketch/Fig8.svg' | relative_url }}" target="_blank" rel="noopener" aria-label="Open Bleach sketch at full size in a new tab">
        <img src="{{ '/assets/img/sketch/Fig8.svg' | relative_url }}" alt="Bleach character sketch" width="4032" height="3024" decoding="async">
      </a>
      <figcaption>Bleach</figcaption>
    </figure>
  </section>
  <section aria-labelledby="portrait-sketch">
    <h2 id="portrait-sketch">Portrait</h2>
    <figure class="sketch-work">
      <a class="sketch-frame" href="{{ '/assets/img/sketch/Fig6.svg' | relative_url }}" target="_blank" rel="noopener" aria-label="Open Hope portrait at full size in a new tab">
        <img src="{{ '/assets/img/sketch/Fig6.svg' | relative_url }}" alt="Hope portrait sketch" width="792" height="1097" decoding="async">
      </a>
      <figcaption>Hope</figcaption>
    </figure>
  </section>
</div>

<section class="sketch-anime" aria-labelledby="anime-sketches">
  <div class="sketch-section-heading">
    <h2 id="anime-sketches">Anime</h2>
    <p>Open any drawing to view the original.</p>
  </div>
  <div class="sketch-grid">
    {% assign anime_sketches = 'Fig1,Fig2,Fig5,Fig4,Fig7,Fig3' | split: ',' %}
    {% for sketch in anime_sketches %}
      <figure class="sketch-work">
        <a class="sketch-frame" href="{{ sketch | prepend: '/assets/img/sketch/' | append: '.svg' | relative_url }}" target="_blank" rel="noopener" aria-label="Open anime sketch {{ forloop.index }} at full size in a new tab">
          <img src="{{ sketch | prepend: '/assets/img/sketch/' | append: '.svg' | relative_url }}" alt="Anime character drawing {{ forloop.index }}" loading="lazy" decoding="async">
        </a>
      </figure>
    {% endfor %}
  </div>
</section>
