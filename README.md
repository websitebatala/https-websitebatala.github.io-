# https-websitebatala.github.io-
Site for zakho restaurant 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Xwaringeh Zakho | Authentic Kurdish Cuisine</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Cinzel:wght@400;600;700&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --gold: #c9a84c;
    --gold-light: #e8c97a;
    --gold-dark: #9a7a2e;
    --cream: #f5efe6;
    --dark: #0f0a04;
    --dark2: #1a1208;
    --dark3: #241a0a;
    --text: #d4c5a9;
    --text-muted: #8a7a5e;
    --red-accent: #8b2a1a;
    --green-accent: #2a4a1e;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Montserrat', sans-serif;
    background: var(--dark);
    color: var(--text);
    overflow-x: hidden;
    cursor: none;
  }

  /* Custom cursor */
  .cursor {
    width: 12px; height: 12px;
    background: var(--gold);
    border-radius: 50%;
    position: fixed;
    top: 0; left: 0;
    pointer-events: none;
    z-index: 9999;
    transition: transform 0.15s ease;
    mix-blend-mode: screen;
  }
  .cursor-ring {
    width: 36px; height: 36px;
    border: 1px solid var(--gold);
    border-radius: 50%;
    position: fixed;
    top: 0; left: 0;
    pointer-events: none;
    z-index: 9998;
    transition: all 0.3s ease;
    opacity: 0.6;
  }

  /* ── NOISE TEXTURE OVERLAY ── */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.05'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 1;
    opacity: 0.4;
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0;
    z-index: 1000;
    padding: 1.5rem 4rem;
    display: flex; align-items: center; justify-content: space-between;
    transition: all 0.4s ease;
  }
  nav.scrolled {
    background: rgba(10, 6, 2, 0.96);
    backdrop-filter: blur(20px);
    padding: 1rem 4rem;
    border-bottom: 1px solid rgba(201,168,76,0.2);
  }
  .nav-logo {
    font-family: 'Cinzel', serif;
    font-size: 1.4rem;
    color: var(--gold);
    letter-spacing: 0.2em;
    text-decoration: none;
  }
  .nav-logo span { color: var(--cream); }
  .nav-links {
    display: flex; gap: 2.5rem; list-style: none;
  }
  .nav-links a {
    color: var(--text-muted);
    text-decoration: none;
    font-size: 0.7rem;
    font-weight: 500;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    transition: color 0.3s;
    position: relative;
  }
  .nav-links a::after {
    content: '';
    position: absolute; bottom: -4px; left: 0;
    width: 0; height: 1px;
    background: var(--gold);
    transition: width 0.3s;
  }
  .nav-links a:hover { color: var(--gold); }
  .nav-links a:hover::after { width: 100%; }
  .nav-cta {
    background: transparent;
    border: 1px solid var(--gold);
    color: var(--gold);
    padding: 0.6rem 1.8rem;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.7rem;
    font-weight: 500;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    cursor: none;
    transition: all 0.3s;
    text-decoration: none;
  }
  .nav-cta:hover {
    background: var(--gold);
    color: var(--dark);
  }

  /* ── HERO ── */
  .hero {
    height: 100vh; min-height: 700px;
    display: flex; align-items: center; justify-content: center;
    position: relative; overflow: hidden;
    text-align: center;
  }
  .hero-bg {
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse at 30% 60%, rgba(139,42,26,0.25) 0%, transparent 60%),
      radial-gradient(ellipse at 70% 30%, rgba(201,168,76,0.15) 0%, transparent 50%),
      radial-gradient(ellipse at 50% 50%, rgba(42,74,30,0.1) 0%, transparent 70%),
      linear-gradient(160deg, #0f0a04 0%, #1a1208 40%, #0f0a04 100%);
  }
  .hero-pattern {
    position: absolute; inset: 0;
    background-image:
      repeating-linear-gradient(0deg, transparent, transparent 59px, rgba(201,168,76,0.04) 60px),
      repeating-linear-gradient(90deg, transparent, transparent 59px, rgba(201,168,76,0.04) 60px);
    pointer-events: none;
  }
  .hero-ornament {
    position: absolute;
    width: 600px; height: 600px;
    border: 1px solid rgba(201,168,76,0.08);
    border-radius: 50%;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    animation: rotateSlow 60s linear infinite;
  }
  .hero-ornament::before {
    content: '';
    position: absolute; inset: 30px;
    border: 1px solid rgba(201,168,76,0.06);
    border-radius: 50%;
    animation: rotateSlow 40s linear infinite reverse;
  }
  .hero-ornament::after {
    content: '';
    position: absolute; inset: 60px;
    border: 1px solid rgba(201,168,76,0.04);
    border-radius: 50%;
  }
  @keyframes rotateSlow { to { transform: translate(-50%, -50%) rotate(360deg); } }

  .hero-content {
    position: relative; z-index: 2;
    max-width: 900px;
    padding: 2rem;
  }
  .hero-eyebrow {
    font-size: 0.65rem;
    font-weight: 500;
    letter-spacing: 0.4em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 2rem;
    opacity: 0;
    animation: fadeUp 1s ease forwards 0.3s;
    display: flex; align-items: center; justify-content: center; gap: 1rem;
  }
  .hero-eyebrow::before, .hero-eyebrow::after {
    content: '';
    display: block;
    width: 40px; height: 1px;
    background: linear-gradient(90deg, transparent, var(--gold));
  }
  .hero-eyebrow::after { transform: scaleX(-1); }

  .hero-title {
    font-family: 'Cinzel', serif;
    font-size: clamp(3rem, 8vw, 7rem);
    font-weight: 700;
    line-height: 1;
    color: var(--cream);
    margin-bottom: 0.3rem;
    opacity: 0;
    animation: fadeUp 1s ease forwards 0.5s;
  }
  .hero-title span {
    display: block;
    color: var(--gold);
    font-style: italic;
    font-family: 'Cormorant Garamond', serif;
    font-weight: 300;
    font-size: 0.65em;
    letter-spacing: 0.15em;
  }
  .hero-subtitle {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.3rem;
    font-weight: 300;
    font-style: italic;
    color: var(--text-muted);
    margin: 1.5rem 0 3rem;
    line-height: 1.6;
    opacity: 0;
    animation: fadeUp 1s ease forwards 0.7s;
  }
  .hero-actions {
    display: flex; gap: 1.5rem; justify-content: center; flex-wrap: wrap;
    opacity: 0;
    animation: fadeUp 1s ease forwards 0.9s;
  }
  .btn-primary {
    background: var(--gold);
    color: var(--dark);
    padding: 1rem 2.8rem;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.7rem;
    font-weight: 600;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    border: none;
    cursor: none;
    text-decoration: none;
    transition: all 0.3s;
    position: relative; overflow: hidden;
  }
  .btn-primary::before {
    content: '';
    position: absolute; inset: 0;
    background: rgba(255,255,255,0.1);
    transform: translateX(-100%);
    transition: transform 0.4s;
  }
  .btn-primary:hover::before { transform: translateX(0); }
  .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 10px 30px rgba(201,168,76,0.3); }
  .btn-outline {
    background: transparent;
    color: var(--cream);
    padding: 1rem 2.8rem;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.7rem;
    font-weight: 500;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    border: 1px solid rgba(212,197,169,0.4);
    cursor: none;
    text-decoration: none;
    transition: all 0.3s;
  }
  .btn-outline:hover {
    border-color: var(--gold);
    color: var(--gold);
    transform: translateY(-2px);
  }
  .hero-scroll {
    position: absolute; bottom: 2.5rem; left: 50%;
    transform: translateX(-50%);
    display: flex; flex-direction: column; align-items: center; gap: 0.5rem;
    opacity: 0;
    animation: fadeIn 1s ease forwards 1.5s;
    cursor: none;
  }
  .hero-scroll span {
    font-size: 0.6rem; letter-spacing: 0.3em;
    text-transform: uppercase; color: var(--text-muted);
  }
  .scroll-line {
    width: 1px; height: 50px;
    background: linear-gradient(to bottom, var(--gold), transparent);
    animation: scrollLine 2s ease infinite;
  }
  @keyframes scrollLine {
    0% { opacity: 1; transform: scaleY(1) translateY(0); }
    100% { opacity: 0; transform: scaleY(0.5) translateY(20px); }
  }
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  /* ── DIVIDER ── */
  .ornate-divider {
    display: flex; align-items: center; gap: 1.5rem;
    margin: 4rem auto;
    max-width: 400px;
  }
  .ornate-divider::before, .ornate-divider::after {
    content: '';
    flex: 1;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--gold-dark));
  }
  .ornate-divider::after { background: linear-gradient(90deg, var(--gold-dark), transparent); }
  .ornate-divider svg { flex-shrink: 0; }

  /* ── SECTION BASE ── */
  section { position: relative; z-index: 2; }
  .section-label {
    font-size: 0.6rem;
    font-weight: 500;
    letter-spacing: 0.5em;
    text-transform: uppercase;
    color: var(--gold);
    display: flex; align-items: center; gap: 1rem;
  }
  .section-label::before {
    content: '';
    display: block;
    width: 30px; height: 1px;
    background: var(--gold);
  }
  .section-title {
    font-family: 'Cinzel', serif;
    font-size: clamp(2rem, 4vw, 3.5rem);
    color: var(--cream);
    line-height: 1.1;
    margin-top: 0.8rem;
  }
  .section-title em {
    font-family: 'Cormorant Garamond', serif;
    color: var(--gold);
    font-weight: 300;
    font-style: italic;
  }

  /* ── ABOUT ── */
  .about {
    padding: 8rem 4rem;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6rem;
    align-items: center;
    max-width: 1300px;
    margin: 0 auto;
  }
  .about-image-wrap {
    position: relative;
  }
  .about-img-main {
    width: 100%;
    aspect-ratio: 4/5;
    background:
      linear-gradient(160deg, rgba(139,42,26,0.6), rgba(42,74,30,0.4)),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='400' height='500' viewBox='0 0 400 500'%3E%3Crect width='400' height='500' fill='%231a1208'/%3E%3Cg fill='none' stroke='%23c9a84c' stroke-width='0.5' opacity='0.3'%3E%3Ccircle cx='200' cy='250' r='180'/%3E%3Ccircle cx='200' cy='250' r='140'/%3E%3Ccircle cx='200' cy='250' r='100'/%3E%3Cline x1='20' y1='250' x2='380' y2='250'/%3E%3Cline x1='200' y1='70' x2='200' y2='430'/%3E%3Cline x1='73' y1='123' x2='327' y2='377'/%3E%3Cline x1='327' y1='123' x2='73' y2='377'/%3E%3C/g%3E%3Ctext x='200' y='220' text-anchor='middle' fill='%23c9a84c' font-size='72' opacity='0.6'%3E🍛%3C/text%3E%3Ctext x='200' y='320' text-anchor='middle' fill='%23e8c97a' font-size='22' font-family='serif' opacity='0.5'%3Eزاخۆ%3C/text%3E%3C/svg%3E");
    background-size: cover;
    position: relative;
  }
  .about-img-accent {
    position: absolute;
    bottom: -2rem; right: -2rem;
    width: 55%;
    aspect-ratio: 1;
    background:
      linear-gradient(135deg, rgba(201,168,76,0.3), rgba(42,74,30,0.5)),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='250' height='250' viewBox='0 0 250 250'%3E%3Crect width='250' height='250' fill='%230f0a04'/%3E%3Ctext x='125' y='145' text-anchor='middle' font-size='80' opacity='0.7'%3E🌿%3C/text%3E%3C/svg%3E");
    background-size: cover;
    border: 3px solid var(--dark);
  }
  .about-badge {
    position: absolute;
    top: -1.5rem; left: -1.5rem;
    width: 100px; height: 100px;
    background: var(--gold);
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    font-family: 'Cinzel', serif;
    color: var(--dark);
  }
  .about-badge .year { font-size: 1.6rem; font-weight: 700; line-height: 1; }
  .about-badge .est { font-size: 0.5rem; letter-spacing: 0.2em; }
  .about-text p {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.15rem;
    line-height: 1.9;
    color: var(--text-muted);
    margin-top: 1.5rem;
  }
  .about-stats {
    display: grid; grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem; margin-top: 3rem;
    padding-top: 2rem;
    border-top: 1px solid rgba(201,168,76,0.15);
  }
  .stat-item { text-align: center; }
  .stat-num {
    font-family: 'Cinzel', serif;
    font-size: 2.2rem;
    color: var(--gold);
    display: block;
  }
  .stat-label {
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-top: 0.3rem;
  }

  /* ── MENU ── */
  .menu-section {
    background: var(--dark2);
    padding: 8rem 4rem;
    position: relative; overflow: hidden;
  }
  .menu-section::before {
    content: '';
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse at 80% 20%, rgba(201,168,76,0.06) 0%, transparent 50%),
      radial-gradient(ellipse at 20% 80%, rgba(139,42,26,0.08) 0%, transparent 50%);
    pointer-events: none;
  }
  .menu-header {
    text-align: center;
    max-width: 700px;
    margin: 0 auto 5rem;
  }
  .menu-header .section-label { justify-content: center; }
  .menu-header .section-label::before { display: none; }
  .menu-tabs {
    display: flex; gap: 0; justify-content: center;
    margin-bottom: 4rem;
    border: 1px solid rgba(201,168,76,0.2);
    width: fit-content;
    margin-left: auto; margin-right: auto;
  }
  .menu-tab {
    padding: 0.8rem 2.2rem;
    font-size: 0.65rem;
    font-weight: 500;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    cursor: none;
    background: transparent;
    border: none;
    color: var(--text-muted);
    transition: all 0.3s;
    font-family: 'Montserrat', sans-serif;
  }
  .menu-tab:not(:last-child) { border-right: 1px solid rgba(201,168,76,0.2); }
  .menu-tab.active, .menu-tab:hover { background: var(--gold); color: var(--dark); }

  .menu-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 2px;
    max-width: 1200px; margin: 0 auto;
  }
  .menu-item {
    background: var(--dark3);
    padding: 2.5rem;
    border: 1px solid rgba(201,168,76,0.07);
    transition: all 0.4s;
    position: relative; overflow: hidden;
    display: none;
  }
  .menu-item.active { display: block; }
  .menu-item::before {
    content: '';
    position: absolute; top: 0; left: 0;
    width: 3px; height: 0;
    background: var(--gold);
    transition: height 0.4s;
  }
  .menu-item:hover { background: rgba(26,18,8,0.9); transform: translateY(-2px); }
  .menu-item:hover::before { height: 100%; }
  .item-header {
    display: flex; justify-content: space-between; align-items: flex-start;
    margin-bottom: 0.8rem;
  }
  .item-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.25rem;
    font-weight: 600;
    color: var(--cream);
    line-height: 1.2;
    flex: 1; margin-right: 1rem;
  }
  .item-name-krd {
    font-size: 0.85rem;
    color: var(--gold);
    margin-top: 0.2rem;
    font-style: italic;
  }
  .item-price {
    font-family: 'Cinzel', serif;
    font-size: 1rem;
    color: var(--gold);
    white-space: nowrap;
  }
  .item-desc {
    font-size: 0.8rem;
    line-height: 1.7;
    color: var(--text-muted);
  }
  .item-tags {
    display: flex; gap: 0.5rem; flex-wrap: wrap;
    margin-top: 1rem;
  }
  .item-tag {
    font-size: 0.55rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    padding: 0.25rem 0.6rem;
    border: 1px solid;
    color: var(--gold);
    border-color: rgba(201,168,76,0.3);
  }
  .item-tag.spicy { color: #e05c3a; border-color: rgba(224,92,58,0.3); }
  .item-tag.veg { color: #6ab04c; border-color: rgba(106,176,76,0.3); }
  .item-tag.signature { color: var(--gold); background: rgba(201,168,76,0.1); }

  /* ── EXPERIENCE ── */
  .experience {
    padding: 8rem 4rem;
    max-width: 1300px; margin: 0 auto;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6rem;
    align-items: center;
  }
  .features-list {
    margin-top: 3rem;
    display: flex; flex-direction: column; gap: 2rem;
  }
  .feature {
    display: grid; grid-template-columns: 60px 1fr;
    gap: 1.5rem; align-items: start;
  }
  .feature-icon {
    width: 60px; height: 60px;
    border: 1px solid rgba(201,168,76,0.3);
    display: flex; align-items: center; justify-content: center;
    font-size: 1.4rem;
    background: rgba(201,168,76,0.05);
    flex-shrink: 0;
  }
  .feature h4 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.1rem; color: var(--cream);
    margin-bottom: 0.3rem;
  }
  .feature p { font-size: 0.8rem; color: var(--text-muted); line-height: 1.7; }

  .experience-visuals {
    position: relative;
    height: 600px;
  }
  .exp-card {
    position: absolute;
    background: var(--dark3);
    border: 1px solid rgba(201,168,76,0.15);
    padding: 2rem;
  }
  .exp-card-1 { top: 0; left: 0; right: 10%; bottom: 35%; }
  .exp-card-2 { top: 40%; left: 15%; right: 0; bottom: 0; }
  .exp-card-inner {
    height: 100%;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    font-size: 4rem;
  }
  .exp-card-inner span {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1rem; color: var(--gold);
    letter-spacing: 0.15em; margin-top: 0.5rem;
  }
  .exp-card-1 { background: linear-gradient(135deg, rgba(42,74,30,0.3), rgba(26,18,8,0.9)); }
  .exp-card-2 { background: linear-gradient(135deg, rgba(139,42,26,0.3), rgba(26,18,8,0.9)); }

  /* ── SPECIALS BANNER ── */
  .specials-banner {
    background: var(--gold);
    padding: 5rem 4rem;
    text-align: center;
    position: relative; overflow: hidden;
  }
  .specials-banner::before {
    content: '';
    position: absolute; inset: 0;
    background: repeating-linear-gradient(
      45deg,
      transparent, transparent 10px,
      rgba(0,0,0,0.04) 10px, rgba(0,0,0,0.04) 20px
    );
  }
  .specials-banner h2 {
    font-family: 'Cinzel', serif;
    font-size: clamp(1.5rem, 4vw, 3rem);
    color: var(--dark);
    margin-bottom: 1rem;
    position: relative;
  }
  .specials-banner p {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.2rem;
    color: rgba(15,10,4,0.7);
    margin-bottom: 2rem;
    position: relative;
  }
  .specials-banner a {
    background: var(--dark);
    color: var(--gold);
    padding: 1rem 2.8rem;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.7rem;
    font-weight: 600;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    text-decoration: none;
    display: inline-block;
    position: relative;
    transition: all 0.3s;
  }
  .specials-banner a:hover { transform: translateY(-2px); box-shadow: 0 10px 30px rgba(0,0,0,0.3); }

  /* ── GALLERY ── */
  .gallery-section {
    padding: 8rem 4rem;
    background: var(--dark2);
  }
  .gallery-header { text-align: center; margin-bottom: 4rem; }
  .gallery-header .section-label { justify-content: center; }
  .gallery-header .section-label::before { display: none; }
  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    grid-template-rows: repeat(2, 260px);
    gap: 3px;
    max-width: 1300px; margin: 0 auto;
  }
  .gallery-item {
    overflow: hidden;
    position: relative;
    cursor: none;
  }
  .gallery-item-inner {
    width: 100%; height: 100%;
    background-size: cover; background-position: center;
    transition: transform 0.6s ease;
    display: flex; align-items: center; justify-content: center;
    font-size: 3rem;
  }
  .gallery-item:hover .gallery-item-inner { transform: scale(1.05); }
  .gallery-item::after {
    content: '';
    position: absolute; inset: 0;
    background: rgba(15,10,4,0.3);
    transition: background 0.4s;
  }
  .gallery-item:hover::after { background: rgba(15,10,4,0.1); }
  .gallery-item:nth-child(1) { grid-column: span 2; grid-row: span 2; }
  .gallery-item:nth-child(2) { grid-column: span 2; }
  .gallery-item:nth-child(3) { grid-column: span 2; }
  .gallery-item:nth-child(4) { grid-column: span 1; }
  .gallery-item:nth-child(5) { grid-column: span 1; }
  .gallery-item:nth-child(6) { grid-column: span 2; }
  .g1 { background: linear-gradient(135deg, #3a2010, #1a1208); }
  .g2 { background: linear-gradient(135deg, #2a1a08, #3a2818); }
  .g3 { background: linear-gradient(135deg, #1a3010, #0f1a08); }
  .g4 { background: linear-gradient(135deg, #3a1008, #2a0a04); }
  .g5 { background: linear-gradient(135deg, #1a2818, #0a1808); }
  .g6 { background: linear-gradient(135deg, #2a1808, #1a0f04); }

  /* ── TESTIMONIALS ── */
  .testimonials {
    padding: 8rem 4rem;
    position: relative;
  }
  .testimonials-header { text-align: center; margin-bottom: 5rem; }
  .testimonials-header .section-label { justify-content: center; }
  .testimonials-header .section-label::before { display: none; }
  .testimonials-track {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
    max-width: 1200px; margin: 0 auto;
  }
  .testimonial {
    background: var(--dark3);
    border: 1px solid rgba(201,168,76,0.1);
    padding: 3rem 2.5rem;
    position: relative;
    transition: border-color 0.3s;
  }
  .testimonial:hover { border-color: rgba(201,168,76,0.3); }
  .testimonial::before {
    content: '"';
    font-family: 'Cormorant Garamond', serif;
    font-size: 6rem;
    color: rgba(201,168,76,0.15);
    position: absolute;
    top: -1rem; left: 1.5rem;
    line-height: 1;
  }
  .stars {
    color: var(--gold);
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    margin-bottom: 1.5rem;
  }
  .testimonial-text {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.05rem;
    font-style: italic;
    line-height: 1.8;
    color: var(--text);
    margin-bottom: 2rem;
  }
  .testimonial-author {
    display: flex; align-items: center; gap: 1rem;
    padding-top: 1.5rem;
    border-top: 1px solid rgba(201,168,76,0.1);
  }
  .author-avatar {
    width: 44px; height: 44px;
    border-radius: 50%;
    background: var(--gold);
    display: flex; align-items: center; justify-content: center;
    font-family: 'Cinzel', serif;
    font-size: 0.9rem;
    color: var(--dark);
    font-weight: 700;
    flex-shrink: 0;
  }
  .author-name {
    font-weight: 600; font-size: 0.85rem; color: var(--cream);
  }
  .author-origin {
    font-size: 0.7rem; color: var(--text-muted);
    margin-top: 0.2rem;
  }

  /* ── RESERVATION ── */
  .reservation-section {
    background: var(--dark2);
    padding: 8rem 4rem;
    position: relative; overflow: hidden;
  }
  .reservation-section::before {
    content: '';
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse at 50% 0%, rgba(201,168,76,0.08) 0%, transparent 60%);
    pointer-events: none;
  }
  .reservation-inner {
    max-width: 800px; margin: 0 auto; text-align: center;
  }
  .reservation-inner .section-label { justify-content: center; }
  .reservation-inner .section-label::before { display: none; }
  .form-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
    margin-top: 3rem;
    text-align: left;
  }
  .form-group { display: flex; flex-direction: column; gap: 0.5rem; }
  .form-group.full { grid-column: span 2; }
  .form-group label {
    font-size: 0.6rem;
    font-weight: 500;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
  }
  .form-group input, .form-group select, .form-group textarea {
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(201,168,76,0.2);
    padding: 0.9rem 1.2rem;
    color: var(--cream);
    font-family: 'Montserrat', sans-serif;
    font-size: 0.85rem;
    outline: none;
    transition: border-color 0.3s;
    -webkit-appearance: none;
    cursor: none;
  }
  .form-group select option { background: var(--dark2); }
  .form-group input:focus,
  .form-group select:focus,
  .form-group textarea:focus {
    border-color: var(--gold);
  }
  .form-group textarea { height: 100px; resize: none; }
  .form-submit {
    margin-top: 2rem;
    width: 100%;
    background: var(--gold);
    color: var(--dark);
    padding: 1.2rem;
    border: none;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.7rem;
    font-weight: 700;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    cursor: none;
    transition: all 0.3s;
    position: relative; overflow: hidden;
  }
  .form-submit:hover { background: var(--gold-light); transform: translateY(-2px); box-shadow: 0 10px 30px rgba(201,168,76,0.3); }

  /* ── INFO CARDS ── */
  .info-section {
    padding: 6rem 4rem;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2px;
    max-width: 100%; background: var(--dark3);
  }
  .info-card {
    padding: 4rem 3rem;
    background: var(--dark3);
    border: 1px solid rgba(201,168,76,0.08);
    text-align: center;
    transition: background 0.3s;
  }
  .info-card:hover { background: var(--dark2); }
  .info-icon {
    font-size: 2.5rem; margin-bottom: 1.5rem;
  }
  .info-card h3 {
    font-family: 'Cinzel', serif;
    font-size: 0.8rem;
    letter-spacing: 0.2em;
    color: var(--gold);
    margin-bottom: 1rem;
    text-transform: uppercase;
  }
  .info-card p {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1rem;
    color: var(--text-muted);
    line-height: 1.8;
  }
  .info-card a { color: var(--gold); text-decoration: none; }

  /* ── FOOTER ── */
  footer {
    background: var(--dark);
    padding: 5rem 4rem 2rem;
    border-top: 1px solid rgba(201,168,76,0.1);
    position: relative; z-index: 2;
  }
  .footer-top {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 4rem;
    padding-bottom: 4rem;
    border-bottom: 1px solid rgba(201,168,76,0.08);
  }
  .footer-brand .nav-logo {
    display: block; margin-bottom: 1.5rem; font-size: 1.6rem;
  }
  .footer-brand p {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1rem;
    color: var(--text-muted);
    line-height: 1.8;
    margin-bottom: 2rem;
  }
  .social-links { display: flex; gap: 1rem; }
  .social-link {
    width: 40px; height: 40px;
    border: 1px solid rgba(201,168,76,0.2);
    display: flex; align-items: center; justify-content: center;
    color: var(--text-muted);
    text-decoration: none;
    font-size: 0.9rem;
    transition: all 0.3s;
    cursor: none;
  }
  .social-link:hover { border-color: var(--gold); color: var(--gold); background: rgba(201,168,76,0.05); }
  .footer-col h4 {
    font-family: 'Cinzel', serif;
    font-size: 0.65rem;
    letter-spacing: 0.3em;
    color: var(--gold);
    text-transform: uppercase;
    margin-bottom: 1.8rem;
  }
  .footer-col ul { list-style: none; display: flex; flex-direction: column; gap: 0.9rem; }
  .footer-col ul li a {
    color: var(--text-muted);
    text-decoration: none;
    font-size: 0.85rem;
    transition: color 0.3s;
    font-family: 'Cormorant Garamond', serif;
  }
  .footer-col ul li a:hover { color: var(--cream); }
  .footer-bottom {
    padding-top: 2rem;
    display: flex; justify-content: space-between; align-items: center;
  }
  .footer-bottom p {
    font-size: 0.7rem;
    color: var(--text-muted);
    letter-spacing: 0.1em;
  }
  .footer-bottom span { color: var(--gold); }

  /* ── FLOATING BADGE ── */
  .float-badge {
    position: fixed;
    bottom: 2rem; right: 2rem;
    z-index: 500;
    background: var(--gold);
    color: var(--dark);
    padding: 1rem 1.5rem;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.65rem;
    font-weight: 700;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    text-decoration: none;
    display: flex; align-items: center; gap: 0.7rem;
    transition: all 0.3s;
    cursor: none;
    box-shadow: 0 10px 40px rgba(201,168,76,0.4);
    animation: floatPulse 3s ease infinite;
  }
  .float-badge:hover { background: var(--gold-light); transform: translateY(-3px); }
  @keyframes floatPulse {
    0%, 100% { box-shadow: 0 10px 40px rgba(201,168,76,0.4); }
    50% { box-shadow: 0 15px 50px rgba(201,168,76,0.6); }
  }

  /* ── REVEAL ANIMATION ── */
  .reveal {
    opacity: 0; transform: translateY(40px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }
  .reveal.visible { opacity: 1; transform: translateY(0); }
  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }

  /* ── RESPONSIVE ── */
  @media (max-width: 1024px) {
    .about, .experience { grid-template-columns: 1fr; gap: 4rem; }
    .testimonials-track { grid-template-columns: 1fr 1fr; }
    .footer-top { grid-template-columns: 1fr 1fr; }
    nav { padding: 1.5rem 2rem; }
    .gallery-grid { grid-template-columns: repeat(3, 1fr); grid-template-rows: repeat(4, 200px); }
    .gallery-item:nth-child(1) { grid-column: span 1; grid-row: span 1; }
    .gallery-item:nth-child(2), .gallery-item:nth-child(3), .gallery-item:nth-child(6) { grid-column: span 1; }
  }
  @media (max-width: 768px) {
    .nav-links, .nav-cta { display: none; }
    .hero-title { font-size: clamp(2.5rem, 10vw, 4rem); }
    .about, .experience, .menu-section, .gallery-section, .reservation-section, .testimonials { padding: 5rem 1.5rem; }
    .info-section { grid-template-columns: 1fr; }
    .testimonials-track { grid-template-columns: 1fr; }
    .footer-top { grid-template-columns: 1fr; gap: 2.5rem; }
    .form-grid { grid-template-columns: 1fr; }
    .form-group.full { grid-column: span 1; }
    .gallery-grid { display: flex; flex-direction: column; height: auto; }
    .gallery-item { height: 200px; }
    .menu-tabs { flex-wrap: wrap; }
  }
</style>
</head>
<body>

<!-- Custom Cursor -->
<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- Floating Reservation Badge -->
<a href="#reservation" class="float-badge">📅 Reserve a Table</a>

<!-- ── NAVIGATION ── -->
<nav id="navbar">
  <a href="#" class="nav-logo">Xwaringeh <span>Zakho</span></a>
  <ul class="nav-links">
    <li><a href="#about">Our Story</a></li>
    <li><a href="#menu">Menu</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#gallery">Gallery</a></li>
    <li><a href="#reservation">Reserve</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="#reservation" class="nav-cta">Book a Table</a>
</nav>

<!-- ── HERO ── -->
<section class="hero" id="home">
  <div class="hero-bg"></div>
  <div class="hero-pattern"></div>
  <div class="hero-ornament"></div>
  <div class="hero-content">
    <div class="hero-eyebrow">Zakho, Kurdistan Region · Since 1998</div>
    <h1 class="hero-title">
      Xwaringeh Zakho
      <span>خواردنگه‌ی زاخۆ</span>
    </h1>
    <p class="hero-subtitle">
      Where ancient Kurdish traditions meet the soul of Zakho —<br>
      every dish a journey through the highlands of Kurdistan.
    </p>
    <div class="hero-actions">
      <a href="#menu" class="btn-primary">Explore Our Menu</a>
      <a href="#about" class="btn-outline">Our Story</a>
    </div>
  </div>
  <div class="hero-scroll">
    <span>Discover</span>
    <div class="scroll-line"></div>
  </div>
</section>

<!-- ── ABOUT ── -->
<section class="about" id="about">
  <div class="about-image-wrap reveal">
    <div class="about-badge">
      <span class="est">EST.</span>
      <span class="year">1998</span>
    </div>
    <div class="about-img-main"></div>
    <div class="about-img-accent"></div>
  </div>
  <div class="about-text">
    <div class="section-label reveal">Our Story</div>
    <h2 class="section-title reveal reveal-delay-1">Rooted in the <em>Heart of Zakho</em></h2>
    <p class="reveal reveal-delay-2">
      Nestled in the historic city of Zakho — where the Little Khabur River meets the ancient Delal Bridge — Xwaringeh Zakho was born from one family's desire to preserve the rich culinary heritage of Iraqi Kurdistan.
    </p>
    <p class="reveal reveal-delay-2">
      For over two decades, our chefs have sourced the finest spices from the local bazaars, hand-selected lamb from the surrounding villages, and crafted recipes passed down through generations. Every plate tells a story of the Kurdish mountains, valleys, and people.
    </p>
    <p class="reveal reveal-delay-3">
      From the smoky aroma of our grilled Tikka to the slow-simmered warmth of our Yaprax, dining at Xwaringeh is not merely a meal — it is a cultural embrace of Zakho's timeless spirit.
    </p>
    <div class="about-stats reveal reveal-delay-3">
      <div class="stat-item">
        <span class="stat-num">26+</span>
        <span class="stat-label">Years of Heritage</span>
      </div>
      <div class="stat-item">
        <span class="stat-num">80+</span>
        <span class="stat-label">Dishes on Menu</span>
      </div>
      <div class="stat-item">
        <span class="stat-num">50K+</span>
        <span class="stat-label">Happy Guests</span>
      </div>
    </div>
  </div>
</section>

<!-- ── MENU ── -->
<section class="menu-section" id="menu">
  <div class="menu-header">
    <div class="section-label reveal">The Menu</div>
    <h2 class="section-title reveal reveal-delay-1">Flavors of <em>Kurdistan</em></h2>
    <p style="font-family:'Cormorant Garamond',serif;font-size:1.05rem;color:var(--text-muted);margin-top:1rem;line-height:1.8;" class="reveal reveal-delay-2">
      Authentic recipes crafted with locally-sourced ingredients, slow-cooked to perfection.
    </p>
  </div>

  <div class="menu-tabs reveal">
    <button class="menu-tab active" data-tab="starters">Starters</button>
    <button class="menu-tab" data-tab="mains">Main Dishes</button>
    <button class="menu-tab" data-tab="grills">Grills</button>
    <button class="menu-tab" data-tab="sides">Sides & Salads</button>
    <button class="menu-tab" data-tab="desserts">Desserts</button>
    <button class="menu-tab" data-tab="drinks">Drinks</button>
  </div>

  <div class="menu-grid">
    <!-- STARTERS -->
    <div class="menu-item active" data-cat="starters">
      <div class="item-header">
        <div><div class="item-name">Hummus Zakho</div><div class="item-name-krd">هووموس زاخۆ</div></div>
        <div class="item-price">IQD 4,500</div>
      </div>
      <div class="item-desc">House-made chickpea hummus blended with roasted garlic, tahini and a drizzle of extra-virgin olive oil, served with freshly baked Kurdish flatbread.</div>
      <div class="item-tags"><span class="item-tag veg">Vegetarian</span><span class="item-tag signature">Chef's Pick</span></div>
    </div>
    <div class="menu-item active" data-cat="starters">
      <div class="item-header">
        <div><div class="item-name">Fattoush Salad</div><div class="item-name-krd">سەلاتەی فتووش</div></div>
        <div class="item-price">IQD 3,500</div>
      </div>
      <div class="item-desc">Crisp romaine, tomato, cucumber, radish, pomegranate seeds and toasted pita chips tossed in a tangy sumac-lemon dressing.</div>
      <div class="item-tags"><span class="item-tag veg">Vegetarian</span></div>
    </div>
    <div class="menu-item active" data-cat="starters">
      <div class="item-header">
        <div><div class="item-name">Mast û Khyar</div><div class="item-name-krd">ماست و خیار</div></div>
        <div class="item-price">IQD 3,000</div>
      </div>
      <div class="item-desc">Thick strained yoghurt with diced cucumber, dried mint, garlic and a hint of dried rose petals — a refreshing Kurdish classic.</div>
      <div class="item-tags"><span class="item-tag veg">Vegetarian</span></div>
    </div>
    <div class="menu-item active" data-cat="starters">
      <div class="item-header">
        <div><div class="item-name">Kibbeh Mosul</div><div class="item-name-krd">کیبه‌ی موسڵ</div></div>
        <div class="item-price">IQD 5,500</div>
      </div>
      <div class="item-desc">Hand-formed bulgur shells filled with seasoned ground lamb, caramelised onions, pine nuts and warming baharat spice blend, deep-fried to golden perfection.</div>
      <div class="item-tags"><span class="item-tag spicy">Mildly Spiced</span></div>
    </div>

    <!-- MAINS -->
    <div class="menu-item" data-cat="mains">
      <div class="item-header">
        <div><div class="item-name">Yaprax (Dolma)</div><div class="item-name-krd">یاپراخ</div></div>
        <div class="item-price">IQD 9,000</div>
      </div>
      <div class="item-desc">Vine leaves, chard and peppers lovingly stuffed with spiced rice, lamb mince, tomatoes and herbs, slow-cooked in a rich tomato broth for hours.</div>
      <div class="item-tags"><span class="item-tag signature">House Special</span></div>
    </div>
    <div class="menu-item" data-cat="mains">
      <div class="item-header">
        <div><div class="item-name">Qoozi Lamb</div><div class="item-name-krd">قووزی</div></div>
        <div class="item-price">IQD 22,000</div>
      </div>
      <div class="item-desc">Whole leg of lamb marinated in saffron, cardamom and rosewater, slow-roasted for 6 hours over a bed of fragrant basmati rice with raisins and almonds. Serves 2–3.</div>
      <div class="item-tags"><span class="item-tag signature">Signature</span></div>
    </div>
    <div class="menu-item" data-cat="mains">
      <div class="item-header">
        <div><div class="item-name">Biryani Kurdi</div><div class="item-name-krd">بریانی کوردی</div></div>
        <div class="item-price">IQD 12,000</div>
      </div>
      <div class="item-desc">Aged basmati layered with tender lamb shank, fried onions, raisins, cashews, and a golden saffron crust — Kurdistan's festive centrepiece.</div>
      <div class="item-tags"><span class="item-tag signature">Chef's Pick</span></div>
    </div>
    <div class="menu-item" data-cat="mains">
      <div class="item-header">
        <div><div class="item-name">Tepsi Baytinijan</div><div class="item-name-krd">تەپسی بادینجان</div></div>
        <div class="item-price">IQD 8,500</div>
      </div>
      <div class="item-desc">Oven-baked aubergine layered with spiced lamb mince, potato, tomato and onion rings in a rich turmeric tomato sauce.</div>
      <div class="item-tags"><span class="item-tag spicy">Mildly Spiced</span></div>
    </div>

    <!-- GRILLS -->
    <div class="menu-item" data-cat="grills">
      <div class="item-header">
        <div><div class="item-name">Tikka Mashwi</div><div class="item-name-krd">تیکەی مەشوی</div></div>
        <div class="item-price">IQD 11,000</div>
      </div>
      <div class="item-desc">Premium lamb chunks marinated in yoghurt, turmeric and cumin, charcoal-grilled on skewers with char-roasted tomatoes and flatbread. Zakho's signature grill.</div>
      <div class="item-tags"><span class="item-tag signature">Zakho Classic</span></div>
    </div>
    <div class="menu-item" data-cat="grills">
      <div class="item-header">
        <div><div class="item-name">Kubba Grilled</div><div class="item-name-krd">کوبه‌ی مەشوی</div></div>
        <div class="item-price">IQD 9,500</div>
      </div>
      <div class="item-desc">Torpedo-shaped minced lamb and bulgur kebabs seasoned with parsley, onion and seven-spice, flame-grilled and served with pickled vegetables.</div>
      <div class="item-tags"><span class="item-tag spicy">Mildly Spiced</span></div>
    </div>
    <div class="menu-item" data-cat="grills">
      <div class="item-header">
        <div><div class="item-name">Mashawi Platter</div><div class="item-name-krd">پلەی مەشاوی</div></div>
        <div class="item-price">IQD 28,000</div>
      </div>
      <div class="item-desc">A grand feast for two: tikka, kubba, lamb chops, chicken shish, grilled tomatoes and peppers, fresh herbs, bread and garlic sauce. The ultimate Zakho experience.</div>
      <div class="item-tags"><span class="item-tag signature">For Two</span></div>
    </div>
    <div class="menu-item" data-cat="grills">
      <div class="item-header">
        <div><div class="item-name">Chicken Shish</div><div class="item-name-krd">شیشی مریشک</div></div>
        <div class="item-price">IQD 8,000</div>
      </div>
      <div class="item-desc">Free-range chicken marinated in pomegranate molasses, garlic and oregano, skewered and grilled over charcoal until juicy and fragrant.</div>
      <div class="item-tags"></div>
    </div>

    <!-- SIDES & SALADS -->
    <div class="menu-item" data-cat="sides">
      <div class="item-header">
        <div><div class="item-name">Rice Pilaf</div><div class="item-name-krd">برنجی پیلاو</div></div>
        <div class="item-price">IQD 3,000</div>
      </div>
      <div class="item-desc">Fragrant long-grain basmati steamed with saffron, dried barberries and a sprinkle of golden fried onions.</div>
      <div class="item-tags"><span class="item-tag veg">Vegetarian</span></div>
    </div>
    <div class="menu-item" data-cat="sides">
      <div class="item-header">
        <div><div class="item-name">Kurdish Flatbread</div><div class="item-name-krd">نانی کوردی</div></div>
        <div class="item-price">IQD 1,500</div>
      </div>
      <div class="item-desc">Stone-baked thin flatbread brushed with butter and black seed, served warm straight from our traditional tandoor oven.</div>
      <div class="item-tags"><span class="item-tag veg">Vegetarian</span><span class="item-tag signature">Made Fresh</span></div>
    </div>
    <div class="menu-item" data-cat="sides">
      <div class="item-header">
        <div><div class="item-name">Grilled Vegetables</div><div class="item-name-krd">سەوزی مەشوی</div></div>
        <div class="item-price">IQD 4,000</div>
      </div>
      <div class="item-desc">Seasonal vegetables — zucchini, peppers, aubergine and tomatoes — brushed with olive oil and charred on the grill with a pinch of sumac.</div>
      <div class="item-tags"><span class="item-tag veg">Vegan</span></div>
    </div>
    <div class="menu-item" data-cat="sides">
      <div class="item-header">
        <div><div class="item-name">Shepherd's Salad</div><div class="item-name-krd">سەلاتەی شووان</div></div>
        <div class="item-price">IQD 3,500</div>
      </div>
      <div class="item-desc">Finely diced tomato, cucumber, onion, parsley and mint dressed in lemon juice and olive oil — the Kurdish countryside on a plate.</div>
      <div class="item-tags"><span class="item-tag veg">Vegan</span></div>
    </div>

    <!-- DESSERTS -->
    <div class="menu-item" data-cat="desserts">
      <div class="item-header">
        <div><div class="item-name">Baklava Kurdi</div><div class="item-name-krd">بەکلاوای کوردی</div></div>
        <div class="item-price">IQD 4,500</div>
      </div>
      <div class="item-desc">Layers of crispy phyllo filled with crushed pistachios, walnuts and rose-water syrup, baked to a rich amber and dusted with ground cardamom.</div>
      <div class="item-tags"><span class="item-tag signature">House Made</span></div>
    </div>
    <div class="menu-item" data-cat="desserts">
      <div class="item-header">
        <div><div class="item-name">Zangoola</div><div class="item-name-krd">زانگووڵە</div></div>
        <div class="item-price">IQD 3,500</div>
      </div>
      <div class="item-desc">Traditional Kurdish doughnut spirals, golden-fried and soaked in honey and rosewater syrup, topped with crushed pistachios. A beloved Zakho street sweet.</div>
      <div class="item-tags"><span class="item-tag signature">Traditional</span></div>
    </div>
    <div class="menu-item" data-cat="desserts">
      <div class="item-header">
        <div><div class="item-name">Muhallabia</div><div class="item-name-krd">موهەللەبیە</div></div>
        <div class="item-price">IQD 3,000</div>
      </div>
      <div class="item-desc">Silky rose-water milk pudding set with cornflour and garnished with crushed pistachios, pomegranate seeds and a dusting of cinnamon.</div>
      <div class="item-tags"><span class="item-tag veg">Vegetarian</span></div>
    </div>
    <div class="menu-item" data-cat="desserts">
      <div class="item-header">
        <div><div class="item-name">Halwa Kurdi</div><div class="item-name-krd">حەلوای کوردی</div></div>
        <div class="item-price">IQD 3,000</div>
      </div>
      <div class="item-desc">Semolina halva slow-cooked in ghee with saffron, raisins and cardamom, served warm with a dollop of clotted cream.</div>
      <div class="item-tags"><span class="item-tag signature">Chef's Pick</span></div>
    </div>

    <!-- DRINKS -->
    <div class="menu-item" data-cat="drinks">
      <div class="item-header">
        <div><div class="item-name">Kurdish Chai</div><div class="item-name-krd">چایی کوردی</div></div>
        <div class="item-price">IQD 1,500</div>
      </div>
      <div class="item-desc">Strong black tea brewed in a traditional samovar, infused with cardamom and served in elegant glass cups with sugar cubes.</div>
      <div class="item-tags"><span class="item-tag veg">Traditional</span></div>
    </div>
    <div class="menu-item" data-cat="drinks">
      <div class="item-header">
        <div><div class="item-name">Doogh</div><div class="item-name-krd">دووخ</div></div>
        <div class="item-price">IQD 2,000</div>
      </div>
      <div class="item-desc">Chilled sparkling yoghurt drink with dried mint and a pinch of salt — the perfect complement to our grilled dishes and a staple of the Kurdish table.</div>
      <div class="item-tags"><span class="item-tag veg">Vegetarian</span></div>
    </div>
    <div class="menu-item" data-cat="drinks">
      <div class="item-header">
        <div><div class="item-name">Sherbet Pomegranate</div><div class="item-name-krd">شەربەتی هەنار</div></div>
        <div class="item-price">IQD 2,500</div>
      </div>
      <div class="item-desc">Fresh pomegranate juice blended with rose-water, crushed ice, and a hint of lime — vibrant, refreshing and traditionally Kurdish.</div>
      <div class="item-tags"><span class="item-tag veg">Vegan</span></div>
    </div>
    <div class="menu-item" data-cat="drinks">
      <div class="item-header">
        <div><div class="item-name">Ayran</div><div class="item-name-krd">ئایران</div></div>
        <div class="item-price">IQD 1,500</div>
      </div>
      <div class="item-desc">Whipped chilled yoghurt thinned with cold water, lightly salted and served frothy — the traditional accompaniment to every Kurdish feast.</div>
      <div class="item-tags"><span class="item-tag veg">Vegetarian</span></div>
    </div>
  </div>
</section>

<!-- ── EXPERIENCE ── -->
<section class="experience" id="experience">
  <div class="experience-text">
    <div class="section-label reveal">The Experience</div>
    <h2 class="section-title reveal reveal-delay-1">Dine Like a <em>Kurdish Guest</em></h2>
    <div class="features-list">
      <div class="feature reveal reveal-delay-1">
        <div class="feature-icon">🏔️</div>
        <div>
          <h4>Heritage Ambience</h4>
          <p>Our interiors draw from Zakho's ancient architecture — stone arches, copper lanterns, and hand-woven Kurdish kilims create an atmosphere that transports you to the highlands.</p>
        </div>
      </div>
      <div class="feature reveal reveal-delay-2">
        <div class="feature-icon">🔥</div>
        <div>
          <h4>Traditional Tandoor</h4>
          <p>Our wood-fired clay oven has been burning since 1998. Every flatbread, every roast, carries the irreplaceable depth of smoke and clay that no modern oven can replicate.</p>
        </div>
      </div>
      <div class="feature reveal reveal-delay-2">
        <div class="feature-icon">🎶</div>
        <div>
          <h4>Live Kurdish Music</h4>
          <p>Every Friday and Saturday evening, our musicians perform traditional dengbêj and folk melodies, filling the restaurant with the soulful sound of Kurdistan.</p>
        </div>
      </div>
      <div class="feature reveal reveal-delay-3">
        <div class="feature-icon">🌿</div>
        <div>
          <h4>Farm-to-Table Sourcing</h4>
          <p>We partner with local farmers in the Zakho district and the Amadiyah highlands, ensuring only the freshest seasonal produce and free-range meats reach your table.</p>
        </div>
      </div>
    </div>
  </div>
  <div class="experience-visuals reveal reveal-delay-2">
    <div class="exp-card exp-card-1">
      <div class="exp-card-inner">
        🏺
        <span>Stone Courtyard</span>
      </div>
    </div>
    <div class="exp-card exp-card-2">
      <div class="exp-card-inner">
        🕌
        <span>Zakho Heritage</span>
      </div>
    </div>
  </div>
</section>

<!-- ── SPECIALS BANNER ── -->
<div class="specials-banner">
  <h2>Friday Family Feast — Every Week</h2>
  <p>Join us every Friday for our legendary communal Qoozi spread — whole-roasted lamb, biryani, and fresh flatbread. Booking essential.</p>
  <a href="#reservation">Reserve Your Place →</a>
</div>

<!-- ── GALLERY ── -->
<section class="gallery-section" id="gallery">
  <div class="gallery-header">
    <div class="section-label reveal">Gallery</div>
    <h2 class="section-title reveal reveal-delay-1">A Feast for the <em>Eyes</em></h2>
  </div>
  <div class="gallery-grid">
    <div class="gallery-item reveal">
      <div class="gallery-item-inner g1">🍖</div>
    </div>
    <div class="gallery-item reveal reveal-delay-1">
      <div class="gallery-item-inner g2">🥗</div>
    </div>
    <div class="gallery-item reveal reveal-delay-1">
      <div class="gallery-item-inner g3">🌿</div>
    </div>
    <div class="gallery-item reveal reveal-delay-2">
      <div class="gallery-item-inner g4">🍯</div>
    </div>
    <div class="gallery-item reveal reveal-delay-2">
      <div class="gallery-item-inner g5">☕</div>
    </div>
    <div class="gallery-item reveal reveal-delay-3">
      <div class="gallery-item-inner g6">🧆</div>
    </div>
  </div>
</section>

<!-- ── TESTIMONIALS ── -->
<section class="testimonials" id="testimonials">
  <div class="testimonials-header">
    <div class="section-label reveal">Guest Voices</div>
    <h2 class="section-title reveal reveal-delay-1">What Our <em>Guests Say</em></h2>
  </div>
  <div class="testimonials-track">
    <div class="testimonial reveal">
      <div class="stars">★★★★★</div>
      <div class="testimonial-text">The Yaprax here transported me straight back to my grandmother's kitchen in Duhok. The flavours are impeccable — you can taste decades of tradition in every bite.</div>
      <div class="testimonial-author">
        <div class="author-avatar">SA</div>
        <div>
          <div class="author-name">Sardar Aziz</div>
          <div class="author-origin">Erbil, Kurdistan Region</div>
        </div>
      </div>
    </div>
    <div class="testimonial reveal reveal-delay-1">
      <div class="stars">★★★★★</div>
      <div class="testimonial-text">We drove four hours from Mosul just to eat here. The Mashawi Platter is the finest I have ever had — the lamb was perfectly marinated and the service was outstanding.</div>
      <div class="testimonial-author">
        <div class="author-avatar">LM</div>
        <div>
          <div class="author-name">Layla Mohammed</div>
          <div class="author-origin">Mosul, Iraq</div>
        </div>
      </div>
    </div>
    <div class="testimonial reveal reveal-delay-2">
      <div class="stars">★★★★★</div>
      <div class="testimonial-text">As a food journalist, I have eaten Kurdish food across three countries. Xwaringeh Zakho stands among the finest — the Biryani Kurdi alone is worth the journey to this beautiful city.</div>
      <div class="testimonial-author">
        <div class="author-avatar">KH</div>
        <div>
          <div class="author-name">Kaveh Hosseini</div>
          <div class="author-origin">Tehran, Iran</div>
        </div>
      </div>
    </div>
    <div class="testimonial reveal">
      <div class="stars">★★★★★</div>
      <div class="testimonial-text">The live music on Friday evening made our anniversary dinner unforgettable. The atmosphere, food, and hospitality together create something truly magical. We will return.</div>
      <div class="testimonial-author">
        <div class="author-avatar">RB</div>
        <div>
          <div class="author-name">Rania & Basel</div>
          <div class="author-origin">Baghdad, Iraq</div>
        </div>
      </div>
    </div>
    <div class="testimonial reveal reveal-delay-1">
      <div class="stars">★★★★★</div>
      <div class="testimonial-text">The Zangoola dessert alone should have a Michelin star. Fresh, crispy, drenched in honey — I ordered three portions and I regret nothing. Will be back next month.</div>
      <div class="testimonial-author">
        <div class="author-avatar">FM</div>
        <div>
          <div class="author-name">Faris Mahmoud</div>
          <div class="author-origin">Zakho, Kurdistan</div>
        </div>
      </div>
    </div>
    <div class="testimonial reveal reveal-delay-2">
      <div class="stars">★★★★★</div>
      <div class="testimonial-text">I visited Zakho specifically to research its cuisine for my book on Mesopotamian food culture. Xwaringeh is the definitive destination — a living archive of Kurdish culinary heritage.</div>
      <div class="testimonial-author">
        <div class="author-avatar">ES</div>
        <div>
          <div class="author-name">Dr. Elena Sanna</div>
          <div class="author-origin">Rome, Italy</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ── RESERVATION ── -->
<section class="reservation-section" id="reservation">
  <div class="reservation-inner">
    <div class="section-label reveal">Reservations</div>
    <h2 class="section-title reveal reveal-delay-1">Reserve Your <em>Table</em></h2>
    <p style="font-family:'Cormorant Garamond',serif;font-size:1.05rem;color:var(--text-muted);margin-top:1rem;line-height:1.8;" class="reveal reveal-delay-2">
      We recommend reserving at least 48 hours in advance, especially for Friday evenings and special celebrations.
    </p>
    <div class="form-grid reveal reveal-delay-2">
      <div class="form-group">
        <label>Full Name</label>
        <input type="text" placeholder="Your name">
      </div>
      <div class="form-group">
        <label>Phone Number</label>
        <input type="tel" placeholder="+964 750 000 0000">
      </div>
      <div class="form-group">
        <label>Date</label>
        <input type="date">
      </div>
      <div class="form-group">
        <label>Time</label>
        <select>
          <option value="">Select a time</option>
          <option>12:00 PM — Lunch</option>
          <option>1:00 PM — Lunch</option>
          <option>2:00 PM — Lunch</option>
          <option>7:00 PM — Dinner</option>
          <option>8:00 PM — Dinner</option>
          <option>9:00 PM — Dinner</option>
        </select>
      </div>
      <div class="form-group">
        <label>Number of Guests</label>
        <select>
          <option>1 Guest</option>
          <option>2 Guests</option>
          <option>3 Guests</option>
          <option>4 Guests</option>
          <option>5 Guests</option>
          <option>6 Guests</option>
          <option>7–10 Guests (Private Room)</option>
          <option>10+ Guests (Large Group)</option>
        </select>
      </div>
      <div class="form-group">
        <label>Occasion</label>
        <select>
          <option>Regular Dining</option>
          <option>Birthday Celebration</option>
          <option>Anniversary</option>
          <option>Business Lunch</option>
          <option>Family Gathering</option>
          <option>Wedding Party</option>
        </select>
      </div>
      <div class="form-group full">
        <label>Special Requests</label>
        <textarea placeholder="Dietary requirements, seating preferences, allergies..."></textarea>
      </div>
      <div class="form-group full">
        <button class="form-submit" onclick="submitReservation()">Confirm Reservation</button>
      </div>
    </div>
  </div>
</section>

<!-- ── INFO CARDS ── -->
<div class="info-section" id="contact">
  <div class="info-card reveal">
    <div class="info-icon">📍</div>
    <h3>Find Us</h3>
    <p>
      Delal Bridge Street, Old Quarter<br>
      Zakho, Duhok Governorate<br>
      Kurdistan Region, Iraq
    </p>
  </div>
  <div class="info-card reveal reveal-delay-1">
    <div class="info-icon">🕐</div>
    <h3>Opening Hours</h3>
    <p>
      <strong style="color:var(--cream)">Lunch:</strong> 12:00 PM – 4:00 PM<br>
      <strong style="color:var(--cream)">Dinner:</strong> 7:00 PM – 11:30 PM<br>
      Open 7 days a week
    </p>
  </div>
  <div class="info-card reveal reveal-delay-2">
    <div class="info-icon">📞</div>
    <h3>Contact Us</h3>
    <p>
      <a href="tel:+9647501234567">+964 750 123 4567</a><br>
      <a href="tel:+9647701234567">+964 770 123 4567</a><br>
      <a href="mailto:info@xwaring-zakho.com">info@xwaring-zakho.com</a>
    </p>
  </div>
</div>

<!-- ── FOOTER ── -->
<footer>
  <div class="footer-top">
    <div class="footer-brand">
      <a href="#" class="nav-logo">Xwaringeh <span>Zakho</span></a>
      <p>A sanctuary of Kurdish culinary heritage in the heart of Zakho, where every meal is a celebration of culture, family, and the timeless flavours of Kurdistan.</p>
      <div class="social-links">
        <a href="#" class="social-link" title="Facebook">f</a>
        <a href="#" class="social-link" title="Instagram">ig</a>
        <a href="#" class="social-link" title="WhatsApp">wa</a>
        <a href="#" class="social-link" title="TikTok">tt</a>
      </div>
    </div>
    <div class="footer-col">
      <h4>Navigate</h4>
      <ul>
        <li><a href="#about">Our Story</a></li>
        <li><a href="#menu">The Menu</a></li>
        <li><a href="#experience">Experience</a></li>
        <li><a href="#gallery">Gallery</a></li>
        <li><a href="#testimonials">Reviews</a></li>
        <li><a href="#reservation">Reservations</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Menu</h4>
      <ul>
        <li><a href="#menu">Starters</a></li>
        <li><a href="#menu">Main Dishes</a></li>
        <li><a href="#menu">Grills</a></li>
        <li><a href="#menu">Sides & Salads</a></li>
        <li><a href="#menu">Desserts</a></li>
        <li><a href="#menu">Beverages</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Info</h4>
      <ul>
        <li><a href="#">Private Dining</a></li>
        <li><a href="#">Group Bookings</a></li>
        <li><a href="#">Catering Events</a></li>
        <li><a href="#">Gift Vouchers</a></li>
        <li><a href="#">Press & Media</a></li>
        <li><a href="#">Careers</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <p>© 2026 <span>Xwaringeh Zakho</span>. All rights reserved. Crafted with pride in Zakho, Kurdistan.</p>
    <p>خواردنگه‌ی زاخۆ — <span>زاخۆ</span></p>
  </div>
</footer>

<script>
  // ── Cursor ──
  const cursor = document.getElementById('cursor');
  const cursorRing = document.getElementById('cursorRing');
  let mx = 0, my = 0, rx = 0, ry = 0;
  document.addEventListener('mousemove', e => {
    mx = e.clientX; my = e.clientY;
    cursor.style.transform = `translate(${mx - 6}px, ${my - 6}px)`;
  });
  function animateRing() {
    rx += (mx - rx) * 0.12;
    ry += (my - ry) * 0.12;
    cursorRing.style.transform = `translate(${rx - 18}px, ${ry - 18}px)`;
    requestAnimationFrame(animateRing);
  }
  animateRing();
  document.querySelectorAll('a, button, .menu-tab, .gallery-item').forEach(el => {
    el.addEventListener('mouseenter', () => {
      cursor.style.transform += ' scale(2)';
      cursorRing.style.transform += ' scale(1.5)';
      cursorRing.style.opacity = '1';
    });
    el.addEventListener('mouseleave', () => {
      cursorRing.style.opacity = '0.6';
    });
  });

  // ── Navbar scroll ──
  const navbar = document.getElementById('navbar');
  window.addEventListener('scroll', () => {
    navbar.classList.toggle('scrolled', window.scrollY > 60);
  });

  // ── Menu tabs ──
  const tabs = document.querySelectorAll('.menu-tab');
  const items = document.querySelectorAll('.menu-item');
  tabs.forEach(tab => {
    tab.addEventListener('click', () => {
      tabs.forEach(t => t.classList.remove('active'));
      tab.classList.add('active');
      const cat = tab.dataset.tab;
      items.forEach(item => {
        item.classList.toggle('active', item.dataset.cat === cat);
      });
    });
  });

  // ── Scroll reveal ──
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12 });
  reveals.forEach(el => observer.observe(el));

  // ── Reservation form ──
  function submitReservation() {
    const btn = document.querySelector('.form-submit');
    btn.textContent = '✓ Reservation Confirmed!';
    btn.style.background = '#2a4a1e';
    btn.style.color = '#6ab04c';
    setTimeout(() => {
      btn.textContent = 'Confirm Reservation';
      btn.style.background = '';
      btn.style.color = '';
    }, 4000);
  }

  // ── Smooth scroll for nav links ──
  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', e => {
      const target = document.querySelector(a.getAttribute('href'));
      if (target) {
        e.preventDefault();
        target.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    });
  });
</script>
</body>
</html>
