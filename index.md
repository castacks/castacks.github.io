---
title: AirLab
subtitle: We research autonomous robots
layout: page
show_sidebar: false
hide_footer: false
hero_height: is-large
hero_image: /img/homepage_slideshow.gif
hero_link: /research/
hero_link_text: See Our Research

hero_link2: /current-members/
hero_link_text2: See Our Team
---

# About Us
Our mission is to advance state-of-the-art autonomy.

We are proud to be part of the [Robotics Institute](https://www.ri.cmu.edu/) at [Carnegie Mellon University](https://www.cmu.edu/).

# Highlights

Explore [DisasterWorld](https://disasterworld.github.io/), a benchmark for multi-robot survivor search in simulated disaster environments.

{% assign posts = site.posts | where:"categories","highlights" %}
<div class="columns is-multiline">
    {% for post in posts %}
    <div class="column is-4-desktop is-6-tablet">
        {% include post-card.html %}
    </div>
    {% endfor %}
</div>
