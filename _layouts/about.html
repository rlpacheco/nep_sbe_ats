---
layout: default
---

<article class="about">
  {% if page.profile %}
    <aside class="profile {{ page.profile.align }}">
      {% if page.profile.image %}
        <img src="{{ page.profile.image | prepend: '/assets/img/' | relative_url }}" alt="{{ site.title }}" class="{% if page.profile.image_circular %}circular{% endif %}">
      {% endif %}
      {% if page.profile.address %}
        <div class="address">{{ page.profile.address }}</div>
      {% endif %}
    </aside>
  {% endif %}

  <div class="about-content">
    {{ content }}
  </div>

  {% if page.news %}
    <section class="news">
      <h2>{% if page.lang == 'en' %}News{% else %}Notícias{% endif %}</h2>
      <ul>
        {% assign news = site.news | sort: 'date' | reverse %}
        {% for item in news limit: 5 %}
          <li>
            <span class="date">{{ item.date | date: '%Y-%m-%d' }}</span> —
            {{ item.content | strip_html | truncate: 200 }}
          </li>
        {% endfor %}
      </ul>
    </section>
  {% endif %}

  {% if page.selected_papers %}
    <section class="selected-papers">
      <h2>{% if page.lang == 'en' %}Selected publications{% else %}Publicações em destaque{% endif %}</h2>
      {% bibliography --query @*[selected=true] %}
    </section>
  {% endif %}
</article>
