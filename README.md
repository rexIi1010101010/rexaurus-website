# rexaurus-website
REXAurus official website — Curiosity Beyond Limits.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>REXAurus — Cinematic Scientific Documentaries</title>
  <style>
    :root {
      --bg: #07080b;
      --surface: #0f1117;
      --surface-hover: #151923;
      --gold: #f5b942;
      --gold-soft: rgba(245, 185, 66, 0.14);
      --gold-glow: rgba(245, 185, 66, 0.35);
      --text: #f3f4f6;
      --muted: #9ca3af;
      --border: rgba(245, 185, 66, 0.22);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background:
        radial-gradient(circle at 50% -10%, rgba(245, 185, 66, 0.18), transparent 48%),
        var(--bg);
      color: var(--text);
      line-height: 1.6;
      min-height: 100vh;
    }

    .container {
      max-width: 960px;
      margin: 0 auto;
      padding: 0 20px;
    }

    /* Header */
    header {
      padding: 22px 0;
      border-bottom: 1px solid rgba(255, 255, 255, 0.06);
    }

    .nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .brand {
      font-size: 1.25rem;
      font-weight: 800;
      letter-spacing: 0.18em;
      color: var(--gold);
      text-decoration: none;
      text-transform: uppercase;
    }

    .nav-links {
      display: flex;
      gap: 18px;
    }

    .nav-links a {
      color: var(--muted);
      text-decoration: none;
      font-size: 0.9rem;
      transition: color 0.2s ease;
    }

    .nav-links a:hover {
      color: var(--gold);
    }

    /* Hero */
    .hero {
      padding: 72px 0 56px;
      text-align: center;
    }

    .badge {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--gold-soft);
      color: var(--gold);
      font-size: 0.78rem;
      font-weight: 600;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      margin-bottom: 22px;
    }

    .hero h1 {
      font-size: clamp(2.2rem, 6vw, 3.8rem);
      line-height: 1.12;
      font-weight: 800;
      letter-spacing: -0.02em;
      margin-bottom: 18px;
    }

    .hero h1 span {
      color: var(--gold);
      text-shadow: 0 0 28px var(--gold-glow);
    }

    .hero p {
      max-width: 620px;
      margin: 0 auto 30px;
      color: var(--muted);
      font-size: 1.05rem;
    }

    .cta-group {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 14px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 12px 24px;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.95rem;
      text-decoration: none;
      transition: transform 0.15s ease, box-shadow 0.2s ease, background 0.2s ease;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background: var(--gold);
      color: #0b0c10;
      box-shadow: 0 0 22px rgba(245, 185, 66, 0.28);
    }

    .btn-primary:hover {
      background: #ffc859;
      box-shadow: 0 0 30px rgba(245, 185, 66, 0.45);
    }

    .btn-outline {
      border: 1px solid var(--border);
      color: var(--text);
      background: rgba(255, 255, 255, 0.02);
    }

    .btn-outline:hover {
      background: var(--gold-soft);
      border-color: var(--gold);
    }

    /* Section Headings */
    section {
      padding: 44px 0;
    }

    .section-title {
      font-size: 1.45rem;
      font-weight: 700;
      margin-bottom: 8px;
      letter-spacing: -0.01em;
    }

    .section-sub {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 26px;
    }

    /* Episode Grid */
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 18px;
    }

    .card {
      background: var(--surface);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 12px;
      padding: 22px;
      transition: border-color 0.2s ease, background 0.2s ease, transform 0.2s ease;
    }

    .card:hover {
      border-color: var(--border);
      background: var(--surface-hover);
      transform: translateY(-2px);
    }

    .tag {
      font-size: 0.72rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.09em;
      color: var(--gold);
      margin-bottom: 10px;
      display: block;
    }

    .card h3 {
      font-size: 1.12rem;
      margin-bottom: 8px;
    }

    .card p {
      color: var(--muted);
      font-size: 0.9rem;
      margin-bottom: 16px;
    }

    .card a {
      color: var(--gold);
      font-size: 0.88rem;
      font-weight: 600;
      text-decoration: none;
    }

    .card a:hover {
      text-decoration: underline;
    }

    /* About Box */
    .about-box {
      background: linear-gradient(135deg, rgba(245, 185, 66, 0.08), rgba(15, 17, 23, 0.95));
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 28px;
    }

    .about-box h2 {
      font-size: 1.35rem;
      margin-bottom: 10px;
      color: var(--gold);
    }

    .about-box p {
      color: #d1d5db;
      font-size: 0.95rem;
    }

    /* Footer */
    footer {
      border-top: 1px solid rgba(255, 255, 255, 0.06);
      padding: 28px 0 40px;
      margin-top: 32px;
      text-align: center;
      color: var(--muted);
      font-size: 0.85rem;
    }

    @media (max-width: 600px) {
      .hero {
        padding: 52px 0 38px;
      }
      .nav-links {
        gap: 12px;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <a href="#" class="brand">REXAurus</a>
      <nav class="nav-links">
        <a href="#episodes">Episodes</a>
        <a href="#about">About</a>
        <a href="#follow">Follow</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <div class="badge">Short-Form Science &amp; Mystery</div>
      <h1>Science, seen through <span>AURUS</span>.</h1>
      <p>
        Cinematic short-form documentaries in Hinglish exploring the hidden forces behind nature, human psychology, and India’s environment.
      </p>
      <div class="cta-group" id="follow">
        <!-- Replace # with your actual YouTube Shorts channel URL -->
        <a href="#" class="btn btn-primary" target="_blank" rel="noopener">Watch on YouTube Shorts</a>
        <!-- Replace # with your actual Facebook Page URL -->
        <a href="#" class="btn btn-outline" target="_blank" rel="noopener">Follow on Facebook</a>
      </div>
    </section>

    <section id="episodes">
      <h2 class="section-title">Featured Episodes</h2>
      <p class="section-sub">Latest stories from the REXAurus documentary archive.</p>

      <div class="grid">
        <article class="card">
          <span class="tag">Environment • Documentary</span>
          <h3>Not Just Plastic: The Real Killer</h3>
          <p>
            Beyond floating bottles, untreated sewage, industrial discharge, agricultural runoff, and pharmaceutical waste quietly threaten Indian rivers.
          </p>
          <a href="#" target="_blank" rel="noopener">Watch Episode &rarr;</a>
        </article>

        <article class="card">
          <span class="tag">Psychology • Short</span>
          <h3>Why We See Faces Everywhere</h3>
          <p>
            From clouds to wall sockets and toast—a quick look into pareidolia and why the human brain is wired to spot familiar patterns.
          </p>
          <a href="#" target="_blank" rel="noopener">Watch Episode &rarr;</a>
        </article>

        <article class="card">
          <span class="tag">Coming Soon</span>
          <h3>Next Investigation</h3>
          <p>
            New cinematic 3D episodes drop regularly on YouTube Shorts and Facebook Reels. Follow to catch the premiere.
          </p>
          <a href="#follow">Stay Updated &rarr;</a>
        </article>
      </div>
    </section>

    <section id="about">
      <div class="about-box">
        <h2>About REXAurus</h2>
        <p>
          Hosted by <strong>AURUS</strong>—a faceless silhouette moving through cinematic 3D architectural spaces—REXAurus breaks down complex scientific and environmental stories into fast, atmospheric short-form videos crafted for curious minds.
        </p>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      &copy; 2026 REXAurus. All rights reserved.
    </div>
  </footer>
</body>
</html>
