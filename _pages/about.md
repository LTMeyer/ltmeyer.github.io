---
layout: about
title: About
permalink: /
subtitle:

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true # crops the image to make it circular
  address:

selected_papers: false # the list is included at the end of this page, with a heading linking to Google Scholar
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items

latest_posts:
  enabled: false # the list is included in the page below, before the publications
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am currently working as a Member of Technical Staff at [The Forecasting Company](https://theforecastingcompany.com). We develop forecasting systems starting with foundational models for time series.

I worked as a researcher and software engineer for [Polymathic AI](https://polymathic-ai.org/) to accelerate science with AI and HPC.

I completed my PhD in computer science and applied mathematics at Université Grenoble Alpes in partnership with INRIA and EDF. My research, under the supervision of [Bruno Raffin](https://team.inria.fr/datamove/team-members/bruno-raffin/), focused on _training deep learning models for numerical simulation at scale_.

<h2>
  <a href="{{ '/blog/' | relative_url }}" style="color: inherit">Latest Posts</a>
</h2>

{% include latest_posts.liquid %}

<h2>
  <a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}" style="color: inherit">Selected Publications</a>
</h2>

{% include selected_papers.liquid %}
