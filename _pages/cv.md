---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Positions
======
* **Assistant Professor**, General Education Center, Wenzao Ursuline University of Languages, Kaohsiung, Taiwan (2026–present)
* **Project Associate Professor**, General Education Center, Wenzao Ursuline University of Languages (until 2026)

<!-- Education: add your degrees here, e.g.
Education
======
* Ph.D. in Physics, ..., year
-->

Research interests
======
* Analogue gravity in Bose–Einstein condensates
* Quasinormal modes, quasi-bound states and Regge poles; spectral instability
* Tidal Love numbers of black holes and exotic compact objects
* Analogue Hawking radiation and entanglement
* Open quantum systems, quantum field theory in curved spacetime, effective field theory

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks and posters
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>

Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
