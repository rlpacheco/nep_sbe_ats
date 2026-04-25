/* ----------------------------------------------------------------
   NEPSBE — estilo base
   Sóbrio, acadêmico, preto e branco com um tom de azul institucional.
   ---------------------------------------------------------------- */

:root {
  --color-text: #1a1a1a;
  --color-muted: #555;
  --color-accent: #1a4d7a;
  --color-bg: #fff;
  --color-border: #e0e0e0;
  --max-width: 800px;
  --font-serif: "Source Serif Pro", "Times New Roman", serif;
  --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: var(--font-serif);
  font-size: 17px;
  line-height: 1.6;
  color: var(--color-text);
  background: var(--color-bg);
}

.container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 1.5rem;
}

/* Header / nav */
.site-header {
  border-bottom: 1px solid var(--color-border);
  padding: 1rem 0;
  margin-bottom: 2rem;
}
.site-header .container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 1rem;
}
.site-title {
  font-family: var(--font-sans);
  font-weight: 700;
  font-size: 1.4rem;
  color: var(--color-text);
  text-decoration: none;
  letter-spacing: 0.02em;
}
.site-nav {
  display: flex;
  gap: 1.2rem;
  flex-wrap: wrap;
}
.site-nav a {
  font-family: var(--font-sans);
  font-size: 0.95rem;
  color: var(--color-muted);
  text-decoration: none;
}
.site-nav a:hover, .site-nav a.active {
  color: var(--color-accent);
}
.lang-switcher {
  font-family: var(--font-sans);
  font-size: 0.85rem;
}
.lang-switcher a { color: var(--color-muted); text-decoration: none; }
.lang-switcher .active { font-weight: 600; color: var(--color-text); }

/* Tipografia */
h1, h2, h3, h4 {
  font-family: var(--font-sans);
  line-height: 1.25;
  color: var(--color-text);
}
h1 { font-size: 2rem; margin-top: 0; }
h2 { font-size: 1.5rem; margin-top: 2.5rem; border-bottom: 1px solid var(--color-border); padding-bottom: 0.3rem; }
h3 { font-size: 1.2rem; margin-top: 2rem; }
a { color: var(--color-accent); }

.page-description {
  color: var(--color-muted);
  font-style: italic;
  margin-top: -0.5rem;
}

/* About: profile aside */
.about .profile {
  float: right;
  width: 220px;
  margin: 0 0 1rem 1.5rem;
  text-align: center;
}
.about .profile img {
  width: 100%;
  height: auto;
  border-radius: 4px;
  border: 1px solid var(--color-border);
}
.about .profile.right { float: right; }
.about .profile.left { float: left; margin: 0 1.5rem 1rem 0; }
.about .profile img.circular { border-radius: 50%; }
.about .profile .address {
  font-size: 0.9rem;
  color: var(--color-muted);
  margin-top: 0.5rem;
}

/* Members grid */
.members-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
  margin: 2rem 0;
}
.member-card {
  border: 1px solid var(--color-border);
  border-radius: 4px;
  padding: 1rem;
}
.member-card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 4px;
  margin-bottom: 0.5rem;
}
.member-card h3 {
  margin: 0.5rem 0 0.25rem 0;
  font-size: 1.1rem;
}
.member-card p {
  font-size: 0.9rem;
  margin: 0.25rem 0;
}

/* Bibliografia (jekyll-scholar) */
.publications ol {
  list-style: none;
  padding-left: 0;
}
.publications li {
  border-bottom: 1px solid var(--color-border);
  padding: 1rem 0;
}
.publications h2.year {
  font-size: 1.3rem;
  color: var(--color-accent);
  border-bottom: 2px solid var(--color-accent);
  padding-bottom: 0.2rem;
  margin-top: 2rem;
}

/* News */
.news ul { list-style: none; padding-left: 0; }
.news li { padding: 0.5rem 0; border-bottom: 1px dotted var(--color-border); }
.news .date { color: var(--color-muted); font-family: var(--font-sans); font-size: 0.9rem; margin-right: 0.5rem; }

/* Footer */
.site-footer {
  border-top: 1px solid var(--color-border);
  margin-top: 4rem;
  padding: 2rem 0;
  font-size: 0.9rem;
  color: var(--color-muted);
}
.site-footer p { margin: 0.3rem 0; }
.site-footer .small { font-size: 0.8rem; }

/* Responsivo */
@media (max-width: 600px) {
  .about .profile { float: none; width: 100%; margin: 0 0 1rem 0; }
  .site-header .container { flex-direction: column; align-items: flex-start; }
}
