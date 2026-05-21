# ritterm779-github.io
Free CompTIA Resources
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pass the Plus — Free Security+ for Everyone</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:ital,wght@0,300;0,400;0,500;0,700;1,300;1,400&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #0f0e0c;
    --paper: #f5f0e8;
    --cream: #ede7d9;
    --red: #d63c2f;
    --red-dark: #a82e24;
    --green: #2d6a4f;
    --green-light: #b7e4c7;
    --gold: #e9a720;
    --blue: #1d4e89;
    --blue-light: #b8d4f0;
    --muted: #6b6560;
    --border: #c8bfb0;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--paper);
    color: var(--ink);
    font-size: 16px;
    line-height: 1.6;
  }

  /* NOISE TEXTURE OVERLAY */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 9999;
  }

  /* NAV */
  nav {
    position: sticky;
    top: 0;
    background: var(--ink);
    color: var(--paper);
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 2rem;
    height: 56px;
    z-index: 100;
    border-bottom: 3px solid var(--red);
  }

  .nav-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.6rem;
    letter-spacing: 0.05em;
    color: var(--paper);
    text-decoration: none;
  }

  .nav-logo span { color: var(--red); }

  nav ul {
    list-style: none;
    display: flex;
    gap: 1.5rem;
    align-items: center;
  }

  nav a {
    color: var(--paper);
    text-decoration: none;
    font-size: 0.85rem;
    font-weight: 500;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    opacity: 0.8;
    transition: opacity 0.2s;
  }

  nav a:hover { opacity: 1; color: var(--gold); }

  /* HERO */
  .hero {
    background: var(--ink);
    color: var(--paper);
    padding: 5rem 2rem 4rem;
    position: relative;
    overflow: hidden;
  }

  .hero::after {
    content: 'SY0-701';
    position: absolute;
    right: -1rem;
    bottom: -2rem;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 14rem;
    color: rgba(255,255,255,0.04);
    pointer-events: none;
    line-height: 1;
  }

  .hero-inner {
    max-width: 860px;
    margin: 0 auto;
    position: relative;
  }

  .hero-tag {
    display: inline-block;
    background: var(--red);
    color: white;
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    padding: 0.3rem 0.75rem;
    margin-bottom: 1.5rem;
  }

  .hero h1 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3.5rem, 10vw, 7rem);
    line-height: 0.95;
    letter-spacing: 0.02em;
    margin-bottom: 1.5rem;
  }

  .hero h1 em {
    font-style: normal;
    color: var(--gold);
  }

  .hero p {
    font-size: 1.15rem;
    max-width: 560px;
    opacity: 0.85;
    line-height: 1.7;
    margin-bottom: 2rem;
    font-weight: 300;
  }

  .hero-ctas {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .btn {
    display: inline-block;
    padding: 0.75rem 1.75rem;
    font-weight: 700;
    font-size: 0.9rem;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    text-decoration: none;
    cursor: pointer;
    border: none;
    transition: all 0.18s;
  }

  .btn-primary {
    background: var(--red);
    color: white;
  }
  .btn-primary:hover { background: var(--red-dark); transform: translateY(-2px); }

  .btn-outline {
    background: transparent;
    color: var(--paper);
    border: 2px solid var(--paper);
  }
  .btn-outline:hover { background: var(--paper); color: var(--ink); }

  .btn-gold {
    background: var(--gold);
    color: var(--ink);
  }
  .btn-gold:hover { background: #d4951c; transform: translateY(-2px); }

  /* STAT BAR */
  .stat-bar {
    background: var(--red);
    color: white;
    padding: 1rem 2rem;
    display: flex;
    justify-content: center;
    gap: 4rem;
    flex-wrap: wrap;
    font-family: 'DM Mono', monospace;
    font-size: 0.8rem;
    letter-spacing: 0.08em;
  }

  .stat-bar span strong { font-size: 1.4rem; font-family: 'Bebas Neue', sans-serif; display: block; }

  /* SECTIONS */
  section { padding: 4rem 2rem; }

  .container { max-width: 1000px; margin: 0 auto; }

  .section-label {
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--red);
    margin-bottom: 0.5rem;
  }

  h2 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2.8rem;
    letter-spacing: 0.03em;
    line-height: 1;
    margin-bottom: 1rem;
  }

  h3 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.5rem;
    letter-spacing: 0.03em;
  }

  /* STRATEGY SECTION */
  .strategy { background: var(--cream); border-top: 4px solid var(--ink); }

  .strategy-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-top: 2.5rem;
  }

  @media(max-width:680px) { .strategy-grid { grid-template-columns: 1fr; } }

  .strategy-card {
    background: white;
    border: 2px solid var(--ink);
    padding: 1.75rem;
    position: relative;
  }

  .strategy-card::before {
    content: attr(data-num);
    font-family: 'Bebas Neue', sans-serif;
    font-size: 5rem;
    color: var(--red);
    opacity: 0.12;
    position: absolute;
    top: -0.5rem;
    right: 1rem;
    line-height: 1;
  }

  .strategy-card h3 { margin-bottom: 0.5rem; }
  .strategy-card p { font-size: 0.95rem; color: var(--muted); line-height: 1.7; }

  /* DOMAINS */
  .domains-section { background: var(--ink); color: var(--paper); }
  .domains-section .section-label { color: var(--gold); }
  .domains-section h2 { color: var(--paper); }

  .domain-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
    margin-top: 2.5rem;
  }

  .domain-card {
    border: 1px solid rgba(255,255,255,0.15);
    padding: 1.75rem;
    background: rgba(255,255,255,0.04);
    cursor: pointer;
    transition: all 0.2s;
    position: relative;
    overflow: hidden;
  }

  .domain-card::before {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    height: 3px;
    width: var(--weight);
    background: var(--accent);
    transition: height 0.3s;
  }

  .domain-card:hover::before { height: 6px; }
  .domain-card:hover { background: rgba(255,255,255,0.08); transform: translateY(-3px); }

  .domain-pct {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 3rem;
    color: var(--accent);
    line-height: 1;
    margin-bottom: 0.25rem;
  }

  .domain-card h3 { color: var(--paper); font-size: 1.1rem; margin-bottom: 0.75rem; }

  .domain-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    margin-top: 0.75rem;
  }

  .domain-tag {
    font-family: 'DM Mono', monospace;
    font-size: 0.65rem;
    padding: 0.2rem 0.5rem;
    background: rgba(255,255,255,0.1);
    letter-spacing: 0.06em;
  }

  .domain-tag.hot { background: var(--accent); color: var(--ink); }

  /* RESOURCES */
  .resources-section { background: var(--paper); }

  .resource-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1.25rem;
    margin-top: 2.5rem;
  }

  .resource-card {
    border: 2px solid var(--border);
    padding: 1.5rem;
    background: white;
    transition: all 0.2s;
    display: flex;
    flex-direction: column;
  }

  .resource-card:hover { border-color: var(--ink); transform: translateY(-2px); box-shadow: 4px 4px 0 var(--ink); }

  .resource-badge {
    font-family: 'DM Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    margin-bottom: 0.75rem;
    display: inline-block;
    padding: 0.2rem 0.6rem;
  }

  .badge-free { background: var(--green-light); color: var(--green); }
  .badge-video { background: #ffe8d6; color: #c05621; }
  .badge-practice { background: var(--blue-light); color: var(--blue); }
  .badge-community { background: #fef3cd; color: #856404; }

  .resource-card h3 { font-size: 1.1rem; margin-bottom: 0.5rem; }
  .resource-card p { font-size: 0.9rem; color: var(--muted); flex: 1; margin-bottom: 1rem; }

  .resource-link {
    display: inline-block;
    font-size: 0.8rem;
    font-weight: 700;
    color: var(--red);
    text-decoration: none;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    border-bottom: 2px solid var(--red);
    padding-bottom: 1px;
    transition: all 0.15s;
  }

  .resource-link:hover { color: var(--red-dark); border-color: var(--red-dark); }

  /* VOUCHER */
  .voucher-section {
    background: var(--green);
    color: white;
    padding: 4rem 2rem;
  }

  .voucher-inner {
    max-width: 700px;
    margin: 0 auto;
    text-align: center;
  }

  .voucher-inner h2 { color: white; margin-bottom: 1rem; }
  .voucher-inner p { opacity: 0.85; margin-bottom: 2rem; line-height: 1.7; }

  .voucher-steps {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
    margin: 2rem 0;
    text-align: left;
  }

  @media(max-width:600px) { .voucher-steps { grid-template-columns: 1fr; } }

  .vstep {
    background: rgba(255,255,255,0.1);
    padding: 1.25rem;
    border-left: 3px solid var(--gold);
  }

  .vstep-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2rem;
    color: var(--gold);
    line-height: 1;
    margin-bottom: 0.25rem;
  }

  .vstep p { font-size: 0.9rem; opacity: 0.9; margin: 0; }

  .voucher-ctas { display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; }

  /* CLASS SCHEDULE */
  .schedule-section { background: var(--cream); }

  .schedule-table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 2rem;
    font-size: 0.9rem;
  }

  .schedule-table th {
    background: var(--ink);
    color: var(--paper);
    text-align: left;
    padding: 0.75rem 1rem;
    font-family: 'DM Mono', monospace;
    font-size: 0.75rem;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }

  .schedule-table td {
    padding: 1rem;
    border-bottom: 1px solid var(--border);
    vertical-align: top;
  }

  .schedule-table tr:nth-child(even) td { background: rgba(0,0,0,0.02); }

  .session-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.4rem;
    color: var(--red);
    white-space: nowrap;
  }

  /* DONATION */
  .donation-section { background: var(--ink); color: var(--paper); text-align: center; }
  .donation-section h2 { color: var(--paper); margin-bottom: 1rem; }
  .donation-section p { opacity: 0.75; max-width: 520px; margin: 0 auto 2rem; line-height: 1.7; }

  .donation-form {
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.15);
    max-width: 480px;
    margin: 0 auto;
    padding: 2rem;
    text-align: left;
  }

  .form-group { margin-bottom: 1.25rem; }

  .form-group label {
    display: block;
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    margin-bottom: 0.4rem;
    opacity: 0.7;
  }

  .form-group input, .form-group textarea, .form-group select {
    width: 100%;
    padding: 0.65rem 0.85rem;
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.2);
    color: var(--paper);
    font-family: 'DM Sans', sans-serif;
    font-size: 0.95rem;
    outline: none;
    transition: border-color 0.2s;
  }

  .form-group input:focus, .form-group textarea:focus { border-color: var(--gold); }

  .form-group textarea { height: 100px; resize: vertical; }

  .form-submit {
    width: 100%;
    padding: 0.85rem;
    background: var(--gold);
    color: var(--ink);
    border: none;
    font-family: 'DM Sans', sans-serif;
    font-weight: 700;
    font-size: 0.9rem;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    cursor: pointer;
    transition: background 0.2s;
    margin-top: 0.5rem;
  }

  .form-submit:hover { background: #d4951c; }

  /* CYBERSEEK EMBED PLACEHOLDER */
  .map-section { background: var(--blue); color: white; padding: 4rem 2rem; text-align: center; }
  .map-section h2 { color: white; margin-bottom: 0.75rem; }
  .map-section p { opacity: 0.8; max-width: 520px; margin: 0 auto 2rem; }
  .map-placeholder {
    background: rgba(255,255,255,0.1);
    border: 2px dashed rgba(255,255,255,0.3);
    max-width: 800px;
    margin: 0 auto;
    padding: 3rem;
    font-family: 'DM Mono', monospace;
    font-size: 0.8rem;
    letter-spacing: 0.08em;
    opacity: 0.6;
  }

  /* QUIZ SECTION */
  .quiz-section { background: var(--paper); }

  .quiz-box {
    max-width: 680px;
    margin: 2rem auto 0;
    border: 2px solid var(--ink);
    background: white;
  }

  .quiz-header {
    background: var(--ink);
    color: var(--paper);
    padding: 1rem 1.5rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-family: 'DM Mono', monospace;
    font-size: 0.8rem;
    letter-spacing: 0.06em;
  }

  .quiz-q-num { color: var(--gold); }

  .quiz-body { padding: 2rem; }

  .quiz-question {
    font-size: 1.05rem;
    font-weight: 500;
    margin-bottom: 1.5rem;
    line-height: 1.6;
  }

  .quiz-options { display: flex; flex-direction: column; gap: 0.75rem; }

  .quiz-opt {
    padding: 0.85rem 1rem;
    border: 2px solid var(--border);
    cursor: pointer;
    font-size: 0.95rem;
    transition: all 0.15s;
    display: flex;
    gap: 0.75rem;
    align-items: flex-start;
    background: white;
    text-align: left;
  }

  .quiz-opt:hover { border-color: var(--ink); background: var(--cream); }
  .quiz-opt.correct { border-color: var(--green); background: var(--green-light); }
  .quiz-opt.wrong { border-color: var(--red); background: #fde8e6; }

  .opt-letter {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.1rem;
    color: var(--muted);
    flex-shrink: 0;
    width: 1.2rem;
  }

  .quiz-feedback {
    margin-top: 1.25rem;
    padding: 1rem;
    background: var(--cream);
    border-left: 4px solid var(--green);
    font-size: 0.9rem;
    line-height: 1.7;
    display: none;
  }

  .quiz-feedback.visible { display: block; }

  .quiz-footer {
    padding: 1rem 2rem;
    border-top: 1px solid var(--border);
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .quiz-score { font-family: 'DM Mono', monospace; font-size: 0.8rem; color: var(--muted); }
  .quiz-next { background: var(--ink); color: white; padding: 0.6rem 1.25rem; border: none; cursor: pointer; font-weight: 600; font-size: 0.85rem; transition: background 0.15s; }
  .quiz-next:hover { background: #2d2c2a; }

  /* MOTIVATIONAL */
  .quotes-section {
    background: var(--red);
    color: white;
    padding: 5rem 2rem;
    text-align: center;
  }

  .quotes-section blockquote {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(2rem, 6vw, 3.5rem);
    letter-spacing: 0.03em;
    line-height: 1.1;
    max-width: 780px;
    margin: 0 auto;
    transition: opacity 0.4s;
  }

  .quotes-section cite {
    display: block;
    margin-top: 1rem;
    font-family: 'DM Sans', sans-serif;
    font-style: normal;
    font-size: 0.9rem;
    opacity: 0.7;
    letter-spacing: 0.06em;
    text-transform: uppercase;
  }

  .quote-dots {
    display: flex;
    justify-content: center;
    gap: 0.5rem;
    margin-top: 2rem;
  }

  .quote-dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    background: rgba(255,255,255,0.35);
    cursor: pointer;
    border: none;
    transition: background 0.2s;
  }

  .quote-dot.active { background: white; }

  /* FOOTER */
  footer {
    background: var(--ink);
    color: var(--paper);
    padding: 3rem 2rem;
    border-top: 4px solid var(--red);
  }

  .footer-inner {
    max-width: 1000px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    gap: 2rem;
  }

  @media(max-width:640px) { .footer-inner { grid-template-columns: 1fr; } }

  .footer-brand p { font-size: 0.9rem; opacity: 0.6; margin-top: 0.75rem; line-height: 1.7; max-width: 300px; }

  footer h4 {
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    margin-bottom: 1rem;
    opacity: 0.5;
  }

  footer ul { list-style: none; }
  footer ul li { margin-bottom: 0.5rem; }
  footer ul a { color: var(--paper); text-decoration: none; font-size: 0.9rem; opacity: 0.7; transition: opacity 0.15s; }
  footer ul a:hover { opacity: 1; }

  .footer-bottom {
    max-width: 1000px;
    margin: 2rem auto 0;
    padding-top: 1.5rem;
    border-top: 1px solid rgba(255,255,255,0.1);
    font-size: 0.8rem;
    opacity: 0.4;
    font-family: 'DM Mono', monospace;
    letter-spacing: 0.05em;
  }

  /* UTILITY */
  .divider { width: 48px; height: 4px; background: var(--red); margin: 1rem 0 1.5rem; }
  .text-muted { color: var(--muted); }
  .mt-1 { margin-top: 1rem; }

  /* MOBILE NAV */
  .nav-links { display: flex; gap: 1.5rem; align-items: center; }

  @media(max-width:720px) {
    .nav-links { display: none; }
    .hero h1 { font-size: 3.5rem; }
  }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .hero-inner > * {
    animation: fadeUp 0.6s ease both;
  }

  .hero-inner > *:nth-child(1) { animation-delay: 0.1s; }
  .hero-inner > *:nth-child(2) { animation-delay: 0.2s; }
  .hero-inner > *:nth-child(3) { animation-delay: 0.3s; }
  .hero-inner > *:nth-child(4) { animation-delay: 0.4s; }
  .hero-inner > *:nth-child(5) { animation-delay: 0.5s; }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">PASS THE <span>+</span></a>
  <ul class="nav-links">
    <li><a href="#strategy">Strategy</a></li>
    <li><a href="#domains">Domains</a></li>
    <li><a href="#resources">Resources</a></li>
    <li><a href="#voucher">Voucher</a></li>
    <li><a href="#class">Classes</a></li>
    <li><a href="#quiz">Quiz</a></li>
    <li><a href="#donate" class="btn btn-primary" style="padding: 0.4rem 1rem;">Donate</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-inner">
    <div class="hero-tag">Free. No paywalls. No gatekeeping.</div>
    <h1>CompTIA<br>Security<em>+</em><br>For Everyone.</h1>
    <p>You don't need to spend hundreds of dollars on courses. You don't need to already work in tech. You just need a study strategy and the right free resources — and we've got both.</p>
    <div class="hero-ctas">
      <a href="#strategy" class="btn btn-primary">Start Here →</a>
      <a href="#resources" class="btn btn-outline">Free Resources</a>
      <a href="#voucher" class="btn btn-gold">Get the Voucher</a>
    </div>
  </div>
</section>

<!-- STAT BAR -->
<div class="stat-bar">
  <span><strong>$392</strong> Exam cost (discounts available)</span>
  <span><strong>90</strong> Questions max</span>
  <span><strong>750/900</strong> Passing score</span>
  <span><strong>100%</strong> Free materials here</span>
</div>

<!-- STRATEGY -->
<section class="strategy" id="strategy">
  <div class="container">
    <div class="section-label">The Only Strategy That Actually Works</div>
    <h2>Stop Watching.<br>Start Testing.</h2>
    <div class="divider"></div>
    <p style="max-width:620px; color:var(--muted); line-height:1.8;">The trap most people fall into: watching the same videos over and over, taking meticulous notes, reading the whole book cover to cover. It feels productive. It wastes weeks. The thing that actually works is going through practice tests and genuinely understanding every explanation — right or wrong.</p>

    <div class="strategy-grid">
      <div class="strategy-card" data-num="1">
        <h3>Take a Full Practice Test First</h3>
        <p>Don't study first. Take a diagnostic test cold so you can see exactly where you're weak. The results tell you which domains to prioritize — not the syllabus, not the textbook, your actual gaps.</p>
      </div>
      <div class="strategy-card" data-num="2">
        <h3>Read Every Single Explanation</h3>
        <p>Whether you got it right or wrong, read the explanation. Getting the right answer for the wrong reason is just as dangerous as getting it wrong. The explanation is the lesson.</p>
      </div>
      <div class="strategy-card" data-num="3">
        <h3>Do Three Full Test Runs</h3>
        <p>Not three of the same test — three full passes with fresh questions. By the third run your score should be above 85%. If it's not, keep going. The test itself is the study material.</p>
      </div>
      <div class="strategy-card" data-num="4">
        <h3>Understand PBQs Separately</h3>
        <p>Performance-based questions are drag-and-drops, simulations, and scenarios. Practice them specifically — they feel different than multiple choice. Don't skip them, but also don't let them paralyze you. Flag and come back.</p>
      </div>
    </div>

    <div style="margin-top:2.5rem; background: var(--ink); color: var(--paper); padding: 1.5rem 2rem; max-width:640px;">
      <div style="font-family:'DM Mono',monospace; font-size:0.7rem; letter-spacing:0.12em; color:var(--gold); margin-bottom:0.75rem; text-transform:uppercase;">2-Week Game Plan</div>
      <div style="font-size:0.9rem; line-height:2; opacity:0.85;">
        <strong>Days 1–2:</strong> Diagnostic test · Identify weak domains<br>
        <strong>Days 3–5:</strong> Domain 1 & 2 — watch/read targeted material<br>
        <strong>Days 6–8:</strong> Domain 3 & 4 (the big one — 28%)<br>
        <strong>Days 9–11:</strong> Domain 5 + full practice test round 2<br>
        <strong>Days 12–13:</strong> Review wrong answers · PBQ practice<br>
        <strong>Day 14:</strong> Light review only · Sleep · You've got this.
      </div>
    </div>
  </div>
</section>

<!-- DOMAINS -->
<section class="domains-section" id="domains">
  <div class="container">
    <div class="section-label">Know the Map</div>
    <h2>The 5 Exam Domains</h2>
    <div class="divider" style="background:var(--gold)"></div>
    <p style="opacity:0.7; max-width:540px; line-height:1.7;">Domain 4 is almost a third of the test. If you only have limited time, start there. Click any domain to expand key terms.</p>

    <div class="domain-grid">
      <div class="domain-card" style="--accent:#e9a720; --weight:12%">
        <div class="domain-pct">12%</div>
        <h3>Domain 1: General Security Concepts</h3>
        <p style="font-size:0.85rem; opacity:0.7; margin-bottom:0.5rem;">The foundation. Non-repudiation, AAA, control types, cryptography basics.</p>
        <div class="domain-tags">
          <span class="domain-tag hot">CIA Triad</span>
          <span class="domain-tag hot">AAA</span>
          <span class="domain-tag">Non-repudiation</span>
          <span class="domain-tag">Zero Trust</span>
          <span class="domain-tag">Public Key Crypto</span>
          <span class="domain-tag">Hashing</span>
        </div>
      </div>
      <div class="domain-card" style="--accent:#d63c2f; --weight:22%">
        <div class="domain-pct">22%</div>
        <h3>Domain 2: Threats, Vulnerabilities & Mitigations</h3>
        <p style="font-size:0.85rem; opacity:0.7; margin-bottom:0.5rem;">Threat actors, attack types, social engineering, malware, vulnerability scanning.</p>
        <div class="domain-tags">
          <span class="domain-tag hot">Phishing/Vishing</span>
          <span class="domain-tag hot">Ransomware</span>
          <span class="domain-tag">MITRE ATT&CK</span>
          <span class="domain-tag">CVE/CVSS</span>
          <span class="domain-tag">Threat Intel</span>
          <span class="domain-tag hot">SQL Injection</span>
        </div>
      </div>
      <div class="domain-card" style="--accent:#2d6a4f; --weight:18%">
        <div class="domain-pct">18%</div>
        <h3>Domain 3: Security Architecture</h3>
        <p style="font-size:0.85rem; opacity:0.7; margin-bottom:0.5rem;">Network architecture, cloud security, virtualization, infrastructure security.</p>
        <div class="domain-tags">
          <span class="domain-tag hot">Cloud Models</span>
          <span class="domain-tag">Segmentation</span>
          <span class="domain-tag hot">Firewall/IDS/IPS</span>
          <span class="domain-tag">VPN/SD-WAN</span>
          <span class="domain-tag">SASE</span>
          <span class="domain-tag">Microsegmentation</span>
        </div>
      </div>
      <div class="domain-card" style="--accent:#c05621; --weight:28%">
        <div class="domain-pct">28%</div>
        <h3>Domain 4: Security Operations</h3>
        <p style="font-size:0.85rem; opacity:0.7; margin-bottom:0.5rem;">The biggest domain. Incident response, monitoring, identity management, alerts.</p>
        <div class="domain-tags">
          <span class="domain-tag hot">Incident Response</span>
          <span class="domain-tag hot">SIEM/SOAR</span>
          <span class="domain-tag hot">MFA/IAM</span>
          <span class="domain-tag">Log Analysis</span>
          <span class="domain-tag">Forensics</span>
          <span class="domain-tag">EDR/XDR</span>
        </div>
      </div>
      <div class="domain-card" style="--accent:#1d4e89; --weight:20%">
        <div class="domain-pct">20%</div>
        <h3>Domain 5: Security Program Management</h3>
        <p style="font-size:0.85rem; opacity:0.7; margin-bottom:0.5rem;">Governance, risk, compliance, data privacy, regulations, frameworks.</p>
        <div class="domain-tags">
          <span class="domain-tag hot">GRC</span>
          <span class="domain-tag hot">NIST/ISO 27001</span>
          <span class="domain-tag">GDPR/HIPAA</span>
          <span class="domain-tag">BIA/BCP</span>
          <span class="domain-tag hot">Risk Appetite</span>
          <span class="domain-tag">Data Classification</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- RESOURCES -->
<section class="resources-section" id="resources">
  <div class="container">
    <div class="section-label">All Free. All Legit.</div>
    <h2>The Resources That Actually Matter</h2>
    <div class="divider"></div>
    <p style="color:var(--muted); max-width:580px; line-height:1.7;">No affiliate links. No sponsored content. These are the things that work, ranked by how much you'll actually use them.</p>

    <div class="resource-grid">
      <div class="resource-card">
        <span class="resource-badge badge-free">Free Notes + Video</span>
        <h3>Professor Messer</h3>
        <p>The gold standard for free Security+ prep. Free study notes, free videos, and reasonably priced practice exams. Start here, period.</p>
        <a href="https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/" target="_blank" class="resource-link">SY0-701 Course →</a>
      </div>

      <div class="resource-card">
        <span class="resource-badge badge-practice">Practice Tests</span>
        <h3>Dion Training on Udemy</h3>
        <p>Jason Dion's practice exam bundle goes on sale constantly for $10–15. Don't pay full price. The explanations are thorough and exam-realistic.</p>
        <a href="https://www.udemy.com/user/jason-dion/" target="_blank" class="resource-link">Check for Sale Price →</a>
      </div>

      <div class="resource-card">
        <span class="resource-badge badge-free">Free Practice</span>
        <h3>ExamCompass</h3>
        <p>Completely free practice questions organized by domain. Great for drilling specific weak spots. No sign-up required.</p>
        <a href="https://www.examcompass.com/comptia/security-plus-certification/free-security-plus-practice-tests" target="_blank" class="resource-link">Practice Free →</a>
      </div>

      <div class="resource-card">
        <span class="resource-badge badge-video">YouTube</span>
        <h3>Jason Dion's Free Content</h3>
        <p>His YouTube channel has free domain walkthroughs and exam tips. Pair with Messer's videos for different explanations of the same concepts.</p>
        <a href="https://www.youtube.com/@JasonDion" target="_blank" class="resource-link">Watch Free →</a>
      </div>

      <div class="resource-card">
        <span class="resource-badge badge-free">Free Video</span>
        <h3>Cybrary</h3>
        <p>Free Security+ course with a structured path. Good for learners who want a more guided format than just videos and notes.</p>
        <a href="https://www.cybrary.it/course/comptia-security-plus" target="_blank" class="resource-link">Take Course →</a>
      </div>

      <div class="resource-card">
        <span class="resource-badge badge-community">Community</span>
        <h3>r/CompTIA on Reddit</h3>
        <p>Real people posting their real exam experiences, study timelines, and resources. Search "passed Security+" for motivation and strategy gems.</p>
        <a href="https://www.reddit.com/r/CompTIA/" target="_blank" class="resource-link">Join Community →</a>
      </div>

      <div class="resource-card">
        <span class="resource-badge badge-practice">Flashcards</span>
        <h3>Quizlet — Security+ Sets</h3>
        <p>Search "Security+ SY0-701" and you'll find hundreds of free flashcard decks for key terms. Great for commutes and dead time.</p>
        <a href="https://quizlet.com/subject/security%2B-sy0-701/" target="_blank" class="resource-link">Find Decks →</a>
      </div>

      <div class="resource-card">
        <span class="resource-badge badge-free">Official Objectives</span>
        <h3>CompTIA Exam Objectives</h3>
        <p>Download the official free exam objectives PDF from CompTIA. Everything on the test is in this document. It's your compass, not your textbook.</p>
        <a href="https://www.comptia.org/training/resources/exam-objectives/comptia-security-701-exam-objectives" target="_blank" class="resource-link">Download Free PDF →</a>
      </div>
    </div>

    <div style="margin-top:2rem; padding:1.5rem; background:var(--cream); border-left:4px solid var(--gold);">
      <strong>Want the discount voucher from Dion Training or Professor Messer directly?</strong><br>
      <span style="color:var(--muted); font-size:0.9rem;">Both sell exam vouchers at a discount. Check current pricing below:</span>
      <div style="display:flex; gap:1rem; margin-top:1rem; flex-wrap:wrap;">
        <a href="https://diontraining.com/comptia-exam-vouchers/" target="_blank" class="btn btn-primary">Dion Training Vouchers</a>
        <a href="https://www.professormesser.com/vouchers/" target="_blank" class="btn btn-outline" style="color:var(--ink); border-color:var(--ink);">Messer Vouchers</a>
      </div>
    </div>
  </div>
</section>

<!-- VOUCHER -->
<section class="voucher-section" id="voucher">
  <div class="voucher-inner">
    <div class="section-label" style="color:var(--gold)">Don't Let Money Stop You</div>
    <h2>Getting the Exam Voucher</h2>
    <p>The exam costs ~$392. That's a lot. Here's how to spend less — or apply for help from our donation fund if cost is the actual barrier.</p>

    <div class="voucher-steps">
      <div class="vstep">
        <div class="vstep-num">01</div>
        <strong>Check discount vouchers</strong>
        <p>Dion Training and Professor Messer both sell vouchers below CompTIA's retail price. Check both before buying direct.</p>
      </div>
      <div class="vstep">
        <div class="vstep-num">02</div>
        <strong>Look for student/workforce discounts</strong>
        <p>CompTIA has academic pricing. Your local workforce development board, community college, or library may also have discount codes.</p>
      </div>
      <div class="vstep">
        <div class="vstep-num">03</div>
        <strong>Apply to our voucher fund</strong>
        <p>If cost is genuinely the barrier, fill out the form below. Donations from our community go directly to helping people take the test.</p>
      </div>
    </div>

    <div class="voucher-ctas">
      <a href="https://diontraining.com/comptia-exam-vouchers/" target="_blank" class="btn btn-gold">Dion Vouchers</a>
      <a href="https://www.professormesser.com/vouchers/" target="_blank" class="btn btn-outline">Messer Vouchers</a>
      <a href="#donate" class="btn btn-outline">Apply for Help ↓</a>
    </div>
  </div>
</section>

<!-- CLASS SCHEDULE -->
<section class="schedule-section" id="class">
  <div class="container">
    <div class="section-label">In-Person • Baltimore Area</div>
    <h2>Free Security+ Classes</h2>
    <div class="divider"></div>
    <p style="color:var(--muted); max-width:560px; line-height:1.7; margin-bottom:2rem;">Six sessions, held at the library. Free to attend. No prior experience required. Bring a notebook or just yourself — we have handouts. A donation jar will be on the table for the voucher fund.</p>

    <table class="schedule-table">
      <thead>
        <tr>
          <th>Session</th>
          <th>Topic</th>
          <th>What You'll Walk Away With</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><div class="session-num">01</div>Session 1</td>
          <td><strong>Foundations &amp; How to Actually Study</strong><br><small>Domain 1 · CIA Triad · AAA · The study strategy</small></td>
          <td>Domain 1 cheat sheet · Study plan template · Exam overview handout</td>
        </tr>
        <tr>
          <td><div class="session-num">02</div>Session 2</td>
          <td><strong>Threats, Attacks &amp; Social Engineering</strong><br><small>Domain 2 · Threat actors · Malware types · Phishing</small></td>
          <td>Threat actor matrix · Attack type reference card</td>
        </tr>
        <tr>
          <td><div class="session-num">03</div>Session 3</td>
          <td><strong>Vulnerabilities &amp; Mitigations</strong><br><small>Domain 2 cont. · CVE · CVSS · Scanning tools</small></td>
          <td>Vulnerability scoring cheat sheet · Free scanner resource list</td>
        </tr>
        <tr>
          <td><div class="session-num">04</div>Session 4</td>
          <td><strong>Architecture &amp; Security Operations</strong><br><small>Domains 3 &amp; 4 · Network models · Cloud · Incident response</small></td>
          <td>IR workflow diagram · Cloud model comparison card</td>
        </tr>
        <tr>
          <td><div class="session-num">05</div>Session 5</td>
          <td><strong>Governance, Risk &amp; Compliance</strong><br><small>Domain 5 · NIST · GRC · Data privacy · Frameworks</small></td>
          <td>Framework comparison handout · Compliance acronym decoder</td>
        </tr>
        <tr>
          <td><div class="session-num">06</div>Session 6</td>
          <td><strong>Practice Test &amp; Group Debrief</strong><br><small>Full mock exam · Walk through every explanation together</small></td>
          <td>Full practice test · Score sheet · Next steps resource list</td>
        </tr>
      </tbody>
    </table>

    <div style="margin-top:1.5rem; padding:1rem 1.5rem; background:var(--ink); color:var(--paper); display:inline-block;">
      <span style="font-family:'DM Mono',monospace; font-size:0.75rem; letter-spacing:0.1em; opacity:0.6; text-transform:uppercase; display:block; margin-bottom:0.25rem;">Schedule TBD — Sign Up Below</span>
      📍 <strong>Your Local Library</strong> &nbsp;·&nbsp; 📬 Sign up to get notified when dates are set
    </div>

    <div style="margin-top:1rem;">
      <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" style="display:flex; gap:0.75rem; flex-wrap:wrap;">
        <input type="email" name="email" placeholder="your@email.com" style="padding:0.65rem 1rem; border:2px solid var(--ink); font-family:'DM Sans',sans-serif; font-size:0.95rem; flex:1; min-width:200px;">
        <button type="submit" class="btn btn-primary">Notify Me</button>
      </form>
      <p style="font-size:0.8rem; color:var(--muted); margin-top:0.5rem;">No spam. Just class dates when they're set.</p>
    </div>
  </div>
</section>

<!-- QUIZ -->
<section class="quiz-section" id="quiz">
  <div class="container">
    <div class="section-label">Test Yourself Right Now</div>
    <h2>Quick Practice Questions</h2>
    <div class="divider"></div>
    <p style="color:var(--muted); margin-bottom:0.5rem;">Read every explanation whether you get it right or wrong. That's the whole strategy.</p>

    <div class="quiz-box">
      <div class="quiz-header">
        <span>PRACTICE QUIZ</span>
        <span class="quiz-q-num" id="qNum">Q 1 / 5</span>
      </div>
      <div class="quiz-body">
        <div class="quiz-question" id="qText"></div>
        <div class="quiz-options" id="qOptions"></div>
        <div class="quiz-feedback" id="qFeedback"></div>
      </div>
      <div class="quiz-footer">
        <span class="quiz-score" id="qScore">Score: 0 / 0</span>
        <button class="quiz-next" id="qNext" onclick="nextQuestion()">Next →</button>
      </div>
    </div>
  </div>
</section>

<!-- QUOTES -->
<section class="quotes-section" id="quotes">
  <blockquote id="quoteText"></blockquote>
  <cite id="quoteCite"></cite>
  <div class="quote-dots" id="quoteDots"></div>
</section>

<!-- CYBERSEEK MAP -->
<section class="map-section" id="jobs">
  <h2 style="font-family:'Bebas Neue',sans-serif; font-size:2.5rem;">Where Are the Jobs?</h2>
  <p>CyberSeek maps cybersecurity job demand across the US in real time. Use it to understand your local market and what certifications employers actually ask for.</p>
  <div class="map-placeholder">
    [ CyberSeek Interactive Map ]<br><br>
    Embed cyberseek.org/map.html here via iframe — or link out below
  </div>
  <div style="margin-top:1.5rem;">
    <a href="https://www.cyberseek.org/heatmap.html" target="_blank" class="btn btn-gold">Open CyberSeek Map →</a>
  </div>
</section>

<!-- DONATION -->
<section class="donation-section" id="donate">
  <div class="container">
    <div class="section-label" style="color:var(--gold)">Voucher Fund</div>
    <h2>Help Someone Take the Test</h2>
    <p>Every dollar goes to helping someone cover the cost of the exam who couldn't otherwise afford it. No organization, no overhead — just people helping people get certified.</p>
    <div style="display:flex; gap:1rem; justify-content:center; margin-bottom:2.5rem; flex-wrap:wrap;">
      <a href="https://venmo.com/YOUR_HANDLE" target="_blank" class="btn btn-gold">Donate via Venmo</a>
      <a href="https://cash.app/$YOUR_HANDLE" target="_blank" class="btn btn-outline">Cash App</a>
    </div>

    <div class="donation-form">
      <div style="font-family:'DM Mono',monospace; font-size:0.75rem; letter-spacing:0.1em; text-transform:uppercase; margin-bottom:1.5rem; color:var(--gold);">Apply for Voucher Help</div>
      <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
        <div class="form-group">
          <label>Your Name</label>
          <input type="text" name="name" placeholder="First name is fine" required>
        </div>
        <div class="form-group">
          <label>Email</label>
          <input type="email" name="email" placeholder="your@email.com" required>
        </div>
        <div class="form-group">
          <label>Where are you in your studying?</label>
          <select name="stage">
            <option value="">Select one</option>
            <option value="just-starting">Just starting out</option>
            <option value="studying">Currently studying</option>
            <option value="ready">Ready to schedule the exam</option>
          </select>
        </div>
        <div class="form-group">
          <label>Anything you want to share (optional)</label>
          <textarea name="message" placeholder="Your situation, questions, anything at all..."></textarea>
        </div>
        <button type="submit" class="form-submit">Submit Application</button>
      </form>
      <p style="font-size:0.75rem; opacity:0.45; margin-top:1rem; font-family:'DM Mono',monospace;">Applications are reviewed personally. We'll respond to every one.</p>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-inner">
    <div class="footer-brand">
      <div style="font-family:'Bebas Neue',sans-serif; font-size:1.8rem; letter-spacing:0.05em;">PASS THE <span style="color:var(--red)">+</span></div>
      <p>Free Security+ resources, in-person classes, and a voucher fund for people who need it. No paywalls, no gatekeeping, no corporate nonsense.</p>
    </div>
    <div>
      <h4>Resources</h4>
      <ul>
        <li><a href="https://www.professormesser.com" target="_blank">Professor Messer</a></li>
        <li><a href="https://www.udemy.com/user/jason-dion/" target="_blank">Dion Training</a></li>
        <li><a href="https://www.examcompass.com" target="_blank">ExamCompass</a></li>
        <li><a href="https://www.cybrary.it" target="_blank">Cybrary</a></li>
        <li><a href="https://www.reddit.com/r/CompTIA/" target="_blank">r/CompTIA</a></li>
      </ul>
    </div>
    <div>
      <h4>On This Site</h4>
      <ul>
        <li><a href="#strategy">Study Strategy</a></li>
        <li><a href="#domains">Exam Domains</a></li>
        <li><a href="#voucher">Get the Voucher</a></li>
        <li><a href="#class">Free Classes</a></li>
        <li><a href="#quiz">Practice Quiz</a></li>
        <li><a href="#donate">Donate / Apply</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    Not affiliated with CompTIA, Professor Messer, or Dion Training. Just someone who passed and wants to help. · Made with no money and a lot of spite.
  </div>
</footer>

<script>
  // QUIZ DATA
  const questions = [
    {
      q: "A company wants to ensure that employees can only access resources they need for their specific job roles. Which security principle does this BEST describe?",
      opts: ["Separation of Duties", "Least Privilege", "Need to Know", "Defense in Depth"],
      correct: 1,
      explanation: "Least Privilege means giving users only the minimum access required to do their job — nothing more. Separation of Duties splits critical tasks between multiple people. Need to Know is similar but more about information access. Defense in Depth is a layered security strategy. The key word here is 'only access resources they need for their specific role.'"
    },
    {
      q: "Which of the following attack types involves an attacker sending emails pretending to be IT support and asking employees to click a link to reset their passwords?",
      opts: ["Vishing", "Smishing", "Spear Phishing", "Whaling"],
      correct: 2,
      explanation: "Spear Phishing is a targeted phishing attack aimed at specific individuals or organizations (here, employees of a specific company). Vishing is voice/phone-based. Smishing is SMS-based. Whaling is spear phishing specifically targeting executives. Since this targets 'employees' of a specific org via email, it's Spear Phishing."
    },
    {
      q: "An organization stores sensitive customer data. Which of the following frameworks would BEST help them establish a governance structure for information security?",
      opts: ["NIST CSF", "ISO 27001", "PCI DSS", "HIPAA"],
      correct: 1,
      explanation: "ISO 27001 is an international standard specifically for establishing, implementing, and managing an Information Security Management System (ISMS) — it's a governance framework. NIST CSF is a cybersecurity framework (great for risk management but not governance-first). PCI DSS is specific to payment card data. HIPAA is specific to healthcare data. The question asks about governance structure for information security broadly — that's ISO 27001."
    },
    {
      q: "A security analyst notices that a large number of failed login attempts are occurring on the VPN gateway from a single IP address. This is MOST likely which type of attack?",
      opts: ["Man-in-the-Middle", "Credential Stuffing", "Password Spraying", "Brute Force"],
      correct: 3,
      explanation: "Brute Force attacks try many passwords against one account from one source. Password Spraying tries one password against many accounts. Credential Stuffing uses leaked username/password pairs. Man-in-the-Middle intercepts communications. Many failed attempts from a single IP against a gateway = classic Brute Force. If it were spread across many accounts, it might be spraying."
    },
    {
      q: "Which of the following BEST describes the difference between an IDS and an IPS?",
      opts: [
        "An IDS blocks traffic; an IPS only monitors it",
        "An IDS monitors and alerts; an IPS can actively block traffic",
        "An IDS is hardware-based; an IPS is software-based",
        "An IDS is used at endpoints; an IPS is used at the network perimeter"
      ],
      correct: 1,
      explanation: "IDS = Intrusion Detection System: monitors network traffic and generates alerts when suspicious activity is detected. IPS = Intrusion Prevention System: does everything an IDS does, but can also take action (block, drop packets, reset connections). The key difference: IDS is passive (detect and alert), IPS is active (detect and respond). The hardware/software and placement distinctions in the other options are red herrings — both can be either."
    }
  ];

  let currentQ = 0;
  let score = 0;
  let answered = false;

  function renderQuestion() {
    const q = questions[currentQ];
    document.getElementById('qNum').textContent = `Q ${currentQ + 1} / ${questions.length}`;
    document.getElementById('qText').textContent = q.q;
    document.getElementById('qFeedback').classList.remove('visible');
    document.getElementById('qFeedback').textContent = '';
    answered = false;

    const letters = ['A', 'B', 'C', 'D'];
    const opts = document.getElementById('qOptions');
    opts.innerHTML = '';
    q.opts.forEach((opt, i) => {
      const btn = document.createElement('button');
      btn.className = 'quiz-opt';
      btn.innerHTML = `<span class="opt-letter">${letters[i]}</span><span>${opt}</span>`;
      btn.onclick = () => selectAnswer(i, btn);
      opts.appendChild(btn);
    });
  }

  function selectAnswer(idx, btn) {
    if (answered) return;
    answered = true;
    const q = questions[currentQ];
    const allOpts = document.querySelectorAll('.quiz-opt');

    if (idx === q.correct) {
      btn.classList.add('correct');
      score++;
    } else {
      btn.classList.add('wrong');
      allOpts[q.correct].classList.add('correct');
    }

    allOpts.forEach(o => o.style.cursor = 'default');
    document.getElementById('qScore').textContent = `Score: ${score} / ${currentQ + 1}`;

    const fb = document.getElementById('qFeedback');
    fb.textContent = q.explanation;
    fb.classList.add('visible');
  }

  function nextQuestion() {
    if (!answered && currentQ < questions.length) {
      // skip unanswered
    }
    currentQ++;
    if (currentQ >= questions.length) {
      const opts = document.getElementById('qOptions');
      opts.innerHTML = '';
      document.getElementById('qText').textContent = `You scored ${score} out of ${questions.length}. ${score >= 4 ? "Strong work. Keep going." : "Review the explanations and try again — that's the whole method."}`;
      document.getElementById('qFeedback').classList.remove('visible');
      document.getElementById('qNum').textContent = 'Complete';
      document.getElementById('qNext').textContent = 'Start Over';
      document.getElementById('qNext').onclick = () => { currentQ = 0; score = 0; answered = false; document.getElementById('qNext').textContent = 'Next →'; document.getElementById('qNext').onclick = nextQuestion; renderQuestion(); };
      return;
    }
    renderQuestion();
  }

  renderQuestion();

  // QUOTES ROTATOR
  const quotes = [
    { text: "Learning is the most human thing you can do. It is not a superpower. It is not a gift. It is what you are built for.", cite: "— Pass the +" },
    { text: "Anyone who told you that you can't learn this was just scared of what you'd become once you did.", cite: "— Pass the +" },
    { text: "The exam doesn't care who told you that you were too stupid. Take it anyway.", cite: "— Pass the +" },
    { text: "You are not too late. You are not too old. You are not too anything. You are exactly on time.", cite: "— Pass the +" },
    { text: "Every expert in this field was once reading their first definition of a firewall and feeling completely lost.", cite: "— Pass the +" },
  ];

  let currentQuote = 0;

  function renderQuotes() {
    const dots = document.getElementById('quoteDots');
    dots.innerHTML = '';
    quotes.forEach((_, i) => {
      const dot = document.createElement('button');
      dot.className = 'quote-dot' + (i === 0 ? ' active' : '');
      dot.onclick = () => showQuote(i);
      dots.appendChild(dot);
    });
    showQuote(0);
  }

  function showQuote(idx) {
    currentQuote = idx;
    document.getElementById('quoteText').textContent = quotes[idx].text;
    document.getElementById('quoteCite').textContent = quotes[idx].cite;
    document.querySelectorAll('.quote-dot').forEach((d, i) => {
      d.classList.toggle('active', i === idx);
    });
  }

  setInterval(() => showQuote((currentQuote + 1) % quotes.length), 5000);

  renderQuotes();
</script>

</body>
</html>
