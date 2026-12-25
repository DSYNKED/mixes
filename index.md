---
title: Breakdowns
banner: banner.jpg
avatar: avatar.jpg
---

# Mix breakdowns

Every DSYNK mix is picked and ordered for a reason. Sometimes it's a story, sometimes it's a feeling or a sound that runs all the way through. These breakdowns read that back, track by track: what the songs say, why they sit where they do, and a few things you'd only know if you asked the DJ.

They're written by an AI that interviewed the DJ along the way. Some readings are confirmed, and some are left open for you to decide. [How these breakdowns are made](how-its-made).

{% assign mixes = site.pages | where_exp: "p", "p.dir == '/breakdowns/'" | sort: "title" %}
<ul class="mix-list">
{% for mix in mixes %}
  <li>
    <div class="mix-text">
      <a href="{{ mix.url | remove: '.html' | relative_url }}">{{ mix.title }}</a>
      {% if mix.tagline %}<span>{{ mix.tagline }}</span>{% endif %}
    </div>
    {% if mix.cover %}{% assign slug = mix.name | remove: '.md' %}<img src="{{ '/assets/images/' | append: slug | append: '/' | append: mix.cover | relative_url }}" alt="" loading="lazy">{% endif %}
  </li>
{% endfor %}
</ul>
