---
title: Alumni
subtitle: Ordered by year of graduation
layout: default
show_sidebar: false
hide_footer: false
---

<hr>
<h1 style="font-size:35px;">Former Ph.D. Students</h1>
<br>
<div class="columns is-multiline">
{% comment %}
  Sort key = "YYYY" + "MM" + "|" + path, sorted descending.
  Recent graduates come first; within a year, later months come first.
  If graduation_month is missing/unrecognized, MM = "00", so that person falls
  after the dated ones of the same year, in the old (reverse-filename) order.
{% endcomment %}
{% assign past_phds = site.team | where:"category","past_phd" %}
{% assign month_names = "jan,feb,mar,apr,may,jun,jul,aug,sep,oct,nov,dec" | split: "," %}
{% assign sort_keys = "" | split: "" %}
{% for person in past_phds %}
  {% assign mm = "00" %}
  {% assign m = person.graduation_month | downcase | strip | slice: 0, 3 %}
  {% for name in month_names %}
    {% if name == m %}
      {% assign mm = forloop.index | prepend: "0" | slice: -2, 2 %}
    {% endif %}
  {% endfor %}
  {% capture key %}{{ person.graduation_year }}{{ mm }}|{{ person.path }}{% endcapture %}
  {% assign sort_keys = sort_keys | push: key %}
{% endfor %}
{% assign sort_keys = sort_keys | sort | reverse %}
{% for key in sort_keys %}
{% assign key_path = key | split: "|" | last %}
{% assign person = past_phds | where: "path", key_path | first %}
<div class="column is-one-fifth-desktop is-6-tablet">
  <a href="{{ person.url | prepend: site.baseurl }}">
    <div class="card">
      {% if person.image %}
      <div class="card-image">
        <figure class="image is-4by3">
          <img src="{{ person.image }}" alt="{{ person.title }}" />
        </figure>
      </div>
      {% endif %}
      <div class="card-content">
        <p class="title is-5">{{ person.title }}</p>
        <p class="subtitle is-5">{{ person.starting_year }}-{{ person.graduation_year }}</p>
        <p class="subtitle is-5">{{ person.current_status }}</p>
      </div>
    </div>
  </a>
</div>
{% endfor %}
</div>

<hr>
<h1 style="font-size:35px;">Former Master's Students</h1>
<br>
<div class="columns is-multiline">
{% assign sorted_person = site.team | where:"category","past_master" | sort: "graduation_year" | reverse %}
{% for person in sorted_person %}
<div class="column is-one-fifth-desktop is-6-tablet">
  <a href="{{ person.url | prepend: site.baseurl }}">
    <div class="card">
      {% if person.image %}
      <div class="card-image">
        <figure class="image is-4by3">
          <img src="{{ person.image }}" alt="{{ person.title }}" />
        </figure>
      </div>
      {% endif %}
      <div class="card-content">
        <p class="title is-5">{{ person.title }}</p>
        <p class="subtitle is-5">{{ person.starting_year }}-{{ person.graduation_year }}</p>
        <p class="subtitle is-5">{{ person.current_status }}</p>
      </div>
    </div>
  </a>
</div>
{% endfor %}
</div>

<hr>
<h1 style="font-size:35px;">Former Postdoctoral Fellows and Scientists</h1>
<br>
<div class="columns is-multiline">
{% assign sorted_person = site.team | where:"category","past_postdoc" | sort: "graduation_year" | reverse %}
{% for person in sorted_person %}
<div class="column is-one-fifth-desktop is-6-tablet">
  <a href="{{ person.url | prepend: site.baseurl }}">
    <div class="card">
      {% if person.image %}
      <div class="card-image">
        <figure class="image is-4by3">
          <img src="{{ person.image }}" alt="{{ person.title }}" />
        </figure>
      </div>
      {% endif %}
      <div class="card-content">
        <p class="title is-5">{{ person.title }}</p>
        <p class="subtitle is-5">{{ person.starting_year }}-{{ person.graduation_year }}</p>
        <p class="subtitle is-5">{{ person.current_status }}</p>
      </div>
    </div>
  </a>
</div>
{% endfor %}
</div>
