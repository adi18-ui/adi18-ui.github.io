---
layout: page
title: projects
permalink: /projects/
description: Selected research and engineering projects.
nav: true
nav_order: 1
display_categories: [Research, Engineering]
---

<style>
  .portfolio-projects {
    --project-accent: var(--global-theme-color);
    --project-border: var(--global-divider-color);
    --project-muted: var(--global-text-color);
    --project-muted: color-mix(in srgb, var(--global-text-color) 78%, var(--global-bg-color));
    margin: 1.5rem 0 2rem;
  }
  .portfolio-projects .portfolio-project-section + .portfolio-project-section {
    margin-top: 3.25rem;
  }
  .portfolio-projects .portfolio-project-section {
    scroll-margin-top: 5rem;
  }
  .portfolio-projects .portfolio-project-heading {
    font-size: 1.5rem;
    line-height: 1.4;
    font-weight: 600;
    color: var(--global-text-color);
    margin: 0 0 1.5rem;
    padding-bottom: .7rem;
    border-bottom: 1px solid var(--project-border);
  }
  .portfolio-projects .portfolio-project-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 2rem 2.25rem;
  }
  .portfolio-projects .portfolio-project-card {
    box-sizing: border-box;
    display: flex;
    flex-direction: column;
    gap: 1rem;
    min-width: 0;
    padding: 1.05rem;
    border: 1px solid var(--project-border);
    border-radius: 10px;
    background: var(--global-card-bg-color);
    text-decoration: none;
    color: var(--global-text-color);
    transition: border-color .18s ease, box-shadow .18s ease;
  }
  .portfolio-projects .portfolio-project-card:hover,
  .portfolio-projects .portfolio-project-card:focus-visible {
    border-color: var(--project-accent);
    text-decoration: none;
    box-shadow: 0 4px 16px rgba(0, 0, 0, .12);
  }
  .portfolio-projects .portfolio-project-card:focus-visible {
    outline: 2px solid var(--project-accent);
    outline-offset: 3px;
  }
  .portfolio-projects .portfolio-project-image {
    display: block;
    width: 100%;
    height: auto;
    aspect-ratio: 2 / 1;
    object-fit: contain;
    border-radius: 6px;
    background: var(--global-bg-color);
  }
  .portfolio-projects .portfolio-project-body {
    display: flex;
    flex-direction: column;
    flex: 1;
    padding: .15rem .2rem .25rem;
  }
  .portfolio-projects .portfolio-project-body h3 {
    margin: 0 0 .55rem;
    color: var(--global-text-color);
    font-size: 1.25rem;
    font-weight: 600;
    line-height: 1.35;
  }
  .portfolio-projects .portfolio-project-body p {
    margin: 0 0 1.15rem;
    color: var(--project-muted);
    font-size: .95rem;
    line-height: 1.6;
  }
  .portfolio-projects .portfolio-project-link {
    margin-top: auto;
    color: var(--project-accent);
    font-size: .9rem;
    font-weight: 500;
  }
  .portfolio-projects .portfolio-project-link span {
    display: inline-block;
    margin-left: .25rem;
    transition: transform .18s ease;
  }
  .portfolio-projects .portfolio-project-card:hover .portfolio-project-link span {
    transform: translateX(3px);
  }
  @media (max-width: 680px) {
    .portfolio-projects .portfolio-project-grid {
      grid-template-columns: minmax(0, 1fr);
      gap: 1.5rem;
    }
    .portfolio-projects .portfolio-project-section + .portfolio-project-section {
      margin-top: 2.5rem;
    }
  }
  @media (prefers-reduced-motion: reduce) {
    .portfolio-projects .portfolio-project-card,
    .portfolio-projects .portfolio-project-link span {
      transition: none;
    }
  }
</style>

{% assign sorted_projects = site.projects | sort: "importance" %}
{% if site.enable_project_categories and page.display_categories %}
{% assign portfolio_categories = page.display_categories %}
{% else %}
{% assign portfolio_categories = "All projects" | split: "|" %}
{% endif %}

<div class="portfolio-projects" markdown="0">
  {% for category in portfolio_categories %}
  {% if site.enable_project_categories and page.display_categories %}
  {% assign category_projects = sorted_projects | where: "category", category %}
  {% else %}
  {% assign category_projects = sorted_projects %}
  {% endif %}
  {% if category_projects.size > 0 %}
  <section class="portfolio-project-section" id="{{ category | escape }}">
    {% if site.enable_project_categories and page.display_categories %}
    <h2 class="portfolio-project-heading">{{ category | escape }}</h2>
    {% endif %}
    <div class="portfolio-project-grid">
      {% for project in category_projects %}
      {% assign project_link = project.url | relative_url %}
      {% if project.redirect %}
      {% assign project_link = project.redirect %}
      {% endif %}
      <a class="portfolio-project-card" href="{{ project_link | escape }}">
        {% if project.img %}
        <img class="portfolio-project-image" src="{{ project.img | relative_url }}" alt="" loading="lazy" decoding="async">
        {% endif %}
        <div class="portfolio-project-body">
          <h3>{{ project.title | escape }}</h3>
          <p>{{ project.description | escape }}</p>
          <span class="portfolio-project-link">View project <span aria-hidden="true">→</span></span>
        </div>
      </a>
      {% endfor %}
    </div>
  </section>
  {% endif %}
  {% endfor %}
</div>
