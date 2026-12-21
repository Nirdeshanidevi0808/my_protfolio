<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nirdeshani Devi | COPA Portfolio</title>
  <style>
    :root {
      --bg: #f4f7fb;
      --surface: #ffffff;
      --ink: #0f172a;
      --muted: #475569;
      --accent: #0f766e;
      --accent-dark: #115e59;
      --accent-soft: #ccfbf1;
      --border: #e2e8f0;
      --shadow: 0 10px 30px rgba(15, 23, 42, 0.06);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.65;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .wrap {
      max-width: 1060px;
      margin: 0 auto;
      padding: 0 20px;
    }

    /* Top Navigation */
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .nav {
      height: 68px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .brand {
      font-weight: 700;
      font-size: 1.15rem;
      letter-spacing: 0.2px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: var(--accent);
    }

    .nav-links {
      list-style: none;
      display: flex;
      gap: 22px;
      font-size: 0.95rem;
      color: var(--muted);
      font-weight: 500;
    }

    .nav-links a:hover {
      color: var(--accent);
    }

    .nav-cta {
      padding: 8px 16px;
      border-radius: 999px;
      background: var(--accent);
      color: #fff;
      font-size: 0.9rem;
      font-weight: 600;
      transition: background 0.2s ease, transform 0.2s ease;
    }

    .nav-cta:hover {
      background: var(--accent-dark);
      transform: translateY(-1px);
    }

    /* Hero */
    .hero {
      padding: 56px 0 44px;
    }

    .hero-card {
      background: linear-gradient(135deg, #ffffff 0%, #f0fdfa 100%);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 36px;
      box-shadow: var(--shadow);
      display: grid;
      grid-template-columns: 1.4fr 0.9fr;
      gap: 28px;
      align-items: center;
    }

    .trade-pill {
      display: inline-block;
      background: var(--accent-soft);
      color: var(--accent-dark);
      font-weight: 700;
      font-size: 0.82rem;
      padding: 5px 12px;
      border-radius: 999px;
      margin-bottom: 14px;
    }

    .hero h1 {
      font-size: clamp(2rem, 4vw, 2.85rem);
      line-height: 1.15;
      margin-bottom: 12px;
    }

    .hero h1 span {
      color: var(--accent);
    }

    .hero p {
      color: var(--muted);
      font-size: 1.02rem;
      margin-bottom: 22px;
      max-width: 54ch;
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .btn-primary {
      background: var(--accent);
      color: #fff;
      padding: 11px 20px;
      border-radius: 12px;
      font-weight: 600;
      font-size: 0.95rem;
      transition: background 0.2s ease;
    }

    .btn-primary:hover {
      background: var(--accent-dark);
    }

    .btn-ghost {
      background: #fff;
      color: var(--ink);
      border: 1px solid var(--border);
      padding: 11px 20px;
      border-radius: 12px;
      font-weight: 600;
      font-size: 0.95rem;
      transition: border-color 0.2s ease, background 0.2s ease;
    }

    .btn-ghost:hover {
      border-color: var(--accent);
      background: #f8fafc;
    }

    .profile-box {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 24px;
      text-align: center;
    }

    .monogram {
      width: 72px;
      height: 72px;
      margin: 0 auto 12px;
      border-radius: 20px;
      background: linear-gradient(135deg, var(--accent), #0284c7);
      color: #fff;
      font-size: 1.7rem;
      font-weight: 700;
      display: grid;
      place-items: center;
    }

    .profile-box h2 {
      font-size: 1.2rem;
      margin-bottom: 4px;
    }

    .profile-box .role {
      color: var(--accent-dark);
      font-weight: 600;
      font-size: 0.9rem;
      margin-bottom: 16px;
    }

    .meta-list {
      list-style: none;
      text-align: left;
      border-top: 1px solid var(--border);
      padding-top: 14px;
      display: grid;
      gap: 8px;
      font-size: 0.9rem;
      color: var(--muted);
    }

    .meta-list strong {
      color: var(--ink);
    }

    /* Sections */
    section.block {
      padding: 28px 0;
    }

    .section-head {
      margin-bottom: 18px;
    }

    .section-head h2 {
      font-size: 1.55rem;
      letter-spacing: -0.2px;
    }

    .section-head p {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .panel {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 26px;
      box-shadow: var(--shadow);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 18px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 22px;
      box-shadow: 0 4px 16px rgba(15, 23, 42, 0.04);
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .card:hover {
      transform: translateY(-3px);
      border-color: #99f6e4;
    }

    .card h3 {
      font-size: 1.08rem;
      margin-bottom: 8px;
    }

    .card p {
      color: var(--muted);
      font-size: 0.93rem;
    }

    .chips {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 12px;
    }

    .chip {
      background: #f1f5f9;
      color: var(--ink);
      font-size: 0.82rem;
      font-weight: 600;
      padding: 5px 10px;
      border-radius: 8px;
    }

    .badge-label {
      display: inline-block;
      font-size: 0.76rem;
      font-weight: 700;
      color: var(--accent-dark);
      background: var(--accent-soft);
      padding: 3px 9px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    /* Contact */
    .contact-box {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
      flex-wrap: wrap;
    }

    .contact-info p {
      color: var(--muted);
      margin-top: 4px;
    }

    .contact-links {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    .pill-link {
      padding: 9px 15px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: #f8fafc;
      font-size: 0.9rem;
      font-weight: 600;
      transition: all 0.2s ease;
    }

    .pill-link:hover {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
    }

    footer {
      margin-top: 36px;
      padding: 22px 0;
      border-top: 1px solid var(--border);
      color: var(--muted);
      font-size: 0.88rem;
    }

    .foot-inner {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    @media (max-width: 860px) {
      .hero-card,
      .grid-2,
      .grid-3 {
        grid-template-columns: 1fr;
      }

      .hero-card {
        padding: 26px;
      }
    }

    @media (max-width: 640px) {
      .nav-links {
        display: none;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="wrap nav">
      <a href="#top" class="brand">
        <span class="brand-dot"></span>
        <span>Nirdeshani Devi</span>
      </a>
      <ul class="nav-links">
        <li><a href="#about">About</a></li>
        <li><a href="#skills">COPA Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
      <a href="#contact" class="nav-cta">Get in Touch</a>
    </div>
  </header>

  <main id="top">
    <!-- Hero -->
    <section class="hero">
      <div class="wrap">
        <div class="hero-card">
          <div>
            <span class="trade-pill">Trade: COPA</span>
            <h1>Hi, I'm <span>Nirdeshani Devi</span></h1>
            <p>
              Computer Operator and Programming Assistant (COPA) learner creating clean
              web layouts with HTML and CSS, organized office documents, and structured data sheets.
            </p>
            <div class="actions">
              <a href="#projects" class="btn-primary">Explore Projects</a>
              <a href="#skills" class="btn-ghost">View COPA Skills</a>
            </div>
          </div>

          <aside class="profile-box">
            <div class="monogram">ND</div>
            <h2>Nirdeshani Devi</h2>
            <div class="role">COPA Trade Portfolio</div>
            <ul class="meta-list">
              <li><strong>Name:</strong> Nirdeshani Devi</li>
              <li><strong>Trade:</strong> COPA</li>
              <li><strong>Web Skills:</strong> HTML5 &amp; CSS3</li>
              <li><strong>Page Format:</strong> Single-Page Portfolio</li>
            </ul>
          </aside>
        </div>
      </div>
    </section>

    <!-- About -->
    <section id="about" class="block">
      <div class="wrap">
        <div class="section-head">
          <h2>About Me</h2>
          <p>Introduction, learning focus, and practical COPA trade foundation</p>
        </div>
        <div class="panel">
          <p>
            I am <strong>Nirdeshani Devi</strong> from the <strong>COPA</strong> trade. I focus on building
            clear, structured, and responsive web pages using HTML and CSS while strengthening core computer
            operation skills such as documentation, spreadsheets, file organization, and safe digital practices.
          </p>
        </div>
      </div>
    </section>

    <!-- Skills -->
    <section id="skills" class="block">
      <div class="wrap">
        <div class="section-head">
          <h2>COPA Skills</h2>
          <p>Key areas practiced across web design, office productivity, and computer fundamentals</p>
        </div>
        <div class="grid-2">
          <article class="card">
            <h3>Web Design (HTML &amp; CSS)</h3>
            <p>Creating neat page layouts, navigation bars, cards, tables, and mobile-friendly screens.</p>
            <div class="chips">
              <span class="chip">HTML5</span>
              <span class="chip">CSS3</span>
              <span class="chip">Flexbox &amp; Grid</span>
              <span class="chip">Responsive UI</span>
            </div>
          </article>

          <article class="card">
            <h3>Office &amp; Computer Operations</h3>
            <p>Preparing clean documents, spreadsheets, organized folders, and everyday system tasks.</p>
            <div class="chips">
              <span class="chip">Word Processing</span>
              <span class="chip">Spreadsheets</span>
              <span class="chip">Data Entry</span>
              <span class="chip">File Management</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- Projects -->
    <section id="projects" class="block">
      <div class="wrap">
        <div class="section-head">
          <h2>Sample Projects</h2>
          <p>Practice layouts and mini-pages built with HTML and CSS</p>
        </div>
        <div class="grid-3">
          <article class="card">
            <span class="badge-label">HTML + CSS</span>
            <h3>COPA Profile Page</h3>
            <p>A clean single-page portfolio highlighting trade details, skills, and contact options.</p>
          </article>

          <article class="card">
            <span class="badge-label">HTML + CSS</span>
            <h3>Lab &amp; Class Timetable</h3>
            <p>A well-spaced schedule layout for weekly theory sessions, lab practice, and revision.</p>
          </article>

          <article class="card">
            <span class="badge-label">HTML + CSS</span>
            <h3>Student Details Card</h3>
            <p>A structured profile card layout designed for readability across desktop and mobile.</p>
          </article>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="block">
      <div class="wrap">
        <div class="section-head">
          <h2>Contact</h2>
          <p>Direct details for Nirdeshani Devi</p>
        </div>
        <div class="panel contact-box">
          <div class="contact-info">
            <h3>Nirdeshani Devi — COPA Trade</h3>
            <p>Available for learning collaboration, entry-level work, and portfolio updates.</p>
          </div>
          <div class="contact-links">
            <a href="mailto:nirdehanidevi.copa@example.com" class="pill-link">Email Me</a>
            <a href="#top" class="pill-link">Back to Top</a>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap foot-inner">
      <span>© 2026 Nirdeshani Devi — COPA Portfolio</span>
      <span>HTML5 &amp; CSS3 Single Page</span>
    </div>
  </footer>

</body>
</html>
