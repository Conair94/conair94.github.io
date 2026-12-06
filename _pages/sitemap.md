---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

## Pages

- [About me]({{ '/' | relative_url }})
{% for item in site.data.navigation.main %}- [{{ item.title }}]({{ item.url }})
{% endfor %}

{% assign sections = 'publications,portfolio,teaching' | split: ',' %}
{% for section in sections %}
{% assign entries = site[section] | sort: 'date' | reverse %}
{% if entries.size > 0 %}
## {% if section == 'portfolio' %}Projects{% else %}{{ section | capitalize }}{% endif %}

{% for entry in entries %}- [{{ entry.title }}]({{ entry.url | relative_url }})
{% endfor %}
{% endif %}
{% endfor %}

[XML sitemap]({{ '/sitemap.xml' | relative_url }})
