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
  /* Projects page header — approved vertical-accent design. */
  .post > .post-header {
    border-left: 3px solid var(--global-theme-color);
    padding: .06rem 0 .1rem 1rem;
    margin-bottom: 2rem;
  }
  .post > .post-header .post-title {
    font-size: clamp(2.1rem, 4vw, 2.6rem);
    font-weight: 400;
    line-height: 1.15;
    text-transform: capitalize;
    margin: 0 0 .45rem;
  }
  .post > .post-header .post-description {
    font-size: 1rem;
    line-height: 1.5;
    color: var(--global-text-color);
    color: color-mix(in srgb, var(--global-text-color) 78%, var(--global-bg-color));
    margin: 0;
  }
  .portfolio-projects {
    --project-accent: var(--global-theme-color);
    --project-border: var(--global-divider-color);
    --project-muted: var(--global-text-color);
    --project-muted: color-mix(in srgb, var(--global-text-color) 85%, var(--global-bg-color));
    margin: 1.6rem 0 2.5rem;
  }
  .portfolio-projects .portfolio-project-section {
    scroll-margin-top: 5rem;
  }
  .portfolio-projects .portfolio-project-section + .portfolio-project-section {
    margin-top: 3rem;
  }
  .portfolio-projects .portfolio-project-heading {
    font-size: 1.7rem;
    line-height: 1.35;
    font-weight: 600;
    color: var(--global-text-color);
    margin: 0;
    padding-bottom: .7rem;
    border-bottom: 1px solid var(--project-border);
  }
  .portfolio-projects .portfolio-project-list {
    display: flex;
    flex-direction: column;
  }
  .portfolio-projects .portfolio-project-row {
    display: grid;
    grid-template-columns: minmax(0, 35%) minmax(0, 1fr) auto;
    column-gap: clamp(1.25rem, 3vw, 2.2rem);
    align-items: center;
    padding: 1.45rem 0;
    color: var(--global-text-color);
    text-decoration: none;
    min-width: 0;
  }
  .portfolio-projects .portfolio-project-row + .portfolio-project-row {
    border-top: 1px solid var(--project-border);
  }
  .portfolio-projects .portfolio-project-row:hover,
  .portfolio-projects .portfolio-project-row:focus-visible {
    text-decoration: none;
  }
  .portfolio-projects .portfolio-project-row:focus-visible {
    outline: 2px solid var(--project-accent);
    outline-offset: 5px;
    border-radius: 4px;
  }
  .portfolio-projects .portfolio-project-image {
    display: block;
    grid-column: 1;
    width: 100%;
    height: auto;
    aspect-ratio: 2 / 1;
    object-fit: contain;
    border-radius: 6px;
    background: var(--global-bg-color);
  }
  .portfolio-projects .portfolio-project-body {
    grid-column: 2;
    min-width: 0;
  }
  .portfolio-projects .portfolio-project-body h3 {
    margin: 0 0 .5rem;
    color: var(--global-text-color);
    font-size: 1.32rem;
    font-weight: 500;
    line-height: 1.35;
    transition: color .18s ease;
  }
  .portfolio-projects .portfolio-project-row:hover h3,
  .portfolio-projects .portfolio-project-row:focus-visible h3 {
    color: var(--project-accent);
  }
  .portfolio-projects .portfolio-project-body p {
    margin: 0;
    color: var(--project-muted);
    font-size: .98rem;
    line-height: 1.6;
  }
  .portfolio-projects .portfolio-project-link {
    grid-column: 3;
    justify-self: end;
    color: var(--project-accent);
    font-size: .92rem;
    font-weight: 500;
    white-space: nowrap;
  }
  .portfolio-projects .portfolio-project-link span {
    display: inline-block;
    margin-left: .15rem;
    transition: transform .18s ease;
  }
  .portfolio-projects .portfolio-project-row:hover .portfolio-project-link span {
    transform: translateX(3px);
  }
  @media (max-width: 767px) {
    .portfolio-projects .portfolio-project-row {
      grid-template-columns: minmax(0, 36%) minmax(0, 1fr);
      column-gap: 1.3rem;
      row-gap: .75rem;
      padding: 1.35rem 0;
    }
    .portfolio-projects .portfolio-project-image {
      grid-row: 1 / span 2;
      align-self: center;
    }
    .portfolio-projects .portfolio-project-link {
      grid-column: 2;
      justify-self: start;
    }
  }
  @media (max-width: 480px) {
    .portfolio-projects .portfolio-project-row {
      grid-template-columns: minmax(0, 1fr);
      gap: .9rem;
      padding: 1.45rem 0;
    }
    .portfolio-projects .portfolio-project-image,
    .portfolio-projects .portfolio-project-body,
    .portfolio-projects .portfolio-project-link {
      grid-column: 1;
      grid-row: auto;
    }
    .portfolio-projects .portfolio-project-section + .portfolio-project-section {
      margin-top: 2.5rem;
    }
  }
  @media (prefers-reduced-motion: reduce) {
    .portfolio-projects .portfolio-project-body h3,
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
    <div class="portfolio-project-list">
      {% for project in category_projects %}
      {% assign project_link = project.url | relative_url %}
      {% if project.redirect %}
      {% assign project_link = project.redirect %}
      {% endif %}
      <a class="portfolio-project-row" href="{{ project_link | escape }}">
        {% if project.img %}
        <img class="portfolio-project-image" src="{{ project.img | relative_url }}" alt="" loading="lazy" decoding="async">
        {% endif %}
        <div class="portfolio-project-body">
          <h3>{{ project.title | escape }}</h3>
          <p>{{ project.description | escape }}</p>
        </div>
        <span class="portfolio-project-link">View project <span aria-hidden="true">→</span></span>
      </a>
      {% endfor %}
    </div>
  </section>
  {% endif %}
  {% endfor %}
</div>
