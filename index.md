---
layout: default
---

[Sobre mim]({{ '/sobre.html' | relative_url }})

# Meus estudos

{% for post in site.posts %}
- {{ post.date | date: "%d/%m/%Y" }}: [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
