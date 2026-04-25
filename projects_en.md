<header class="site-header">
  <div class="container">
    <a class="site-title" href="{% if page.lang == 'en' %}/en/{% else %}/{% endif %}">{{ site.short_title }}</a>

    <nav class="site-nav">
      {% assign current_lang = page.lang | default: site.default_lang %}
      {% assign nav_pages = site.pages | where: 'nav', true | where: 'lang', current_lang | sort: 'nav_order' %}
      {% for p in nav_pages %}
        <a href="{{ p.permalink | relative_url }}"{% if page.url == p.permalink %} class="active"{% endif %}>{{ p.title }}</a>
      {% endfor %}
    </nav>

    <div class="lang-switcher">
      {% if current_lang == 'pt' %}
        <a href="/en/">EN</a> | <span class="active">PT</span>
      {% else %}
        <span class="active">EN</span> | <a href="/">PT</a>
      {% endif %}
    </div>
  </div>
</header>
