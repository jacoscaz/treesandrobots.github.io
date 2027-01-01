---
title: 'Writings'
layout: page
permalink: /writings.html
feed: /feed.xml
---
{% assign all_tags = site.pages | where: "layout", "tag" | map: "tag" %}
{% include tag-links.html tags=all_tags counts=true %}
{% include post-list.html posts=site.posts %}
