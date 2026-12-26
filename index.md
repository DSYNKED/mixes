---
title: Breakdowns
banner: banner.jpg
---

# Mix Breakdowns

<p class="subtitle">Liner notes for people who like it loud</p>

I'm DSYNK, a DJ. I make mixes: an hour or more of other artists' songs, blended into one, in an order I chose for a reason.

I handed those mixes to an AI and asked it to work out the story each one is telling, from the lyrics, the artists and the order of the songs. Then it interviewed me about what it found. See [How These Breakdowns Are Made](how-its-made).

Pick a mix, press play and read along. Fair warning, check your volume..

{% assign mixes = site.pages | where_exp: "p", "p.dir == '/breakdowns/'" | sort: "date" | reverse %}
<ul class="mix-list">
{% for mix in mixes %}
  <li>
    {% if mix.cover %}{% assign slug = mix.name | remove: '.md' %}<div class="mix-cover"><img src="{{ '/assets/images/' | append: slug | append: '/' | append: mix.cover | relative_url }}" alt="" loading="lazy"></div>{% endif %}
    <div class="mix-text">
      <a href="{{ mix.url | remove: '.html' | relative_url }}">{{ mix.title }}</a>
      {% if mix.genre %}<p class="genre">{{ mix.genre }}</p>{% endif %}
      {% if mix.tagline %}<span>{{ mix.tagline }}</span>{% endif %}
    </div>
    {% if mix.energy %}<div class="energy"><div class="energy-bars" aria-hidden="true">{% assign levels = mix.energy | split: " " %}{% for l in levels %}<i style="height: {{ l }}0%"></i>{% endfor %}</div>Energy ~ {{ mix.energy_note }}</div>{% endif %}
    <p class="go" aria-hidden="true">&rarr; Read the Breakdown</p>
  </li>
{% endfor %}
  <li class="soon">
    <div class="soon-cover" aria-hidden="true"><b>?</b></div>
    <div class="mix-text">
      <a href="more-mixes">Coming Soon..</a>
      <p class="genre">Dubstep, probably</p>
      <span>The next one is on the decks.</span>
    </div>
    <div class="energy"><div class="energy-bars" aria-hidden="true"><i style="height: 30%"></i><i style="height: 50%"></i><i style="height: 40%"></i><i style="height: 70%"></i><i style="height: 50%"></i><i style="height: 80%"></i><i style="height: 60%"></i><i style="height: 90%"></i><i style="height: 70%"></i><i style="height: 90%"></i></div>Energy ~ check your volume..</div>
    <p class="go" aria-hidden="true">&rarr; Find More Mixes</p>
  </li>
</ul>

<p class="subtitle">I'm not the best DJ, but music is my greatest joy, and I do my best to do the original producers justice. Some of these mixes are great, some are rushed, and some are rushed for a reason 💜</p>
