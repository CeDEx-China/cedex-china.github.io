---
title: Summer School
permalink: /summer-school/
nav: false
---

The pages below describe the 2026 summer school programmes, held from 15 June to 3 July 2026. Registration has closed. Information about future programmes will be published when available.

{% for program in site.data.summer_schools %}
### {{ program.name }}

**Audience:** {{ program.audience }}

{{ program.description }}

[2026 programme archive]({{ program.link }})

{% endfor %}
