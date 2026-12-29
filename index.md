---
layout: default
---

```text
[ 0.000000] Initializing c4rvalhais notes...
[ 0.000001] Loading security research modules... OK
[ 0.000002] Mounting /studies... OK
[ 0.000003] Starting webserver... OK
[ 0.000004] Welcome.
```

```text
c4rvalhais@notes:~$ cat /etc/motd
────────────────────────────────────────
Estudos e experimentos
Anotações de campo — segurança, redes, laboratórios.
────────────────────────────────────────
```

```text
c4rvalhais@notes:~$ ls -la /studies
total 8
drwxr-xr-x pre-engagement/
drwxr-xr-x intelligence-gathering/
drwxr-xr-x threat-modeling/
drwxr-xr-x vulnerability-analysis/
drwxr-xr-x exploitation/
drwxr-xr-x post-exploitation/
drwxr-xr-x reporting/
drwxr-xr-x pivoting/
drwxr-xr-x c2/
```

\>> [quem sou eu]({{ '/sobre.html' | relative_url }}) · [todos os estudos]({{ '/estudos.html' | relative_url }})

## Últimos posts

{% for post in site.posts limit:5 %}
- {{ post.date | date: "%d/%m/%Y" }}: [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
