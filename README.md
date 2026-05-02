<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Demo Visual · Espacio Cósmico</title>
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;700;800&family=Space+Mono:ital@0;1&display=swap" rel="stylesheet"/>
  <style>
    :root {
      --bg: #04020f;
      --accent1: #ff4ecd;
      --accent2: #4ef0ff;
      --accent3: #ffe24e;
      --text: #f0eaff;
      --muted: #6e6690;
      --card: rgba(255,255,255,0.04);
      --border: rgba(255,255,255,0.08);
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      background: var(--bg);
      color: var(--text);
      font-family: 'Space Mono', monospace;
      overflow-x: hidden;
      min-height: 100vh;
    }

    body::before {
      content: '';
      position: fixed; inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.06'/%3E%3C/svg%3E");
      background-size: 180px;
      pointer-events: none;
      z-index: 999;
      opacity: 0.5;
    }

    .stars { position: fixed; inset: 0; pointer-events: none; z-index: 0; }
    .star {
      position: absolute;
      border-radius: 50%;
      background: white;
      animation: twinkle var(--d, 3s) ease-in-out infinite;
    }
    @keyframes twinkle {
      0%, 100% { opacity: 0.1; transform: scale(1); }
      50% { opacity: 1; transform: scale(1.4); }
    }

    header {
      position: relative; z-index: 10;
      padding: 2rem 3rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid var(--border);
    }
    .logo {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: 1.4rem;
      letter-spacing: -0.02em;
      background: linear-gradient(90deg, var(--accent1), var(--accent2));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    nav a {
      color: var(--muted);
      text-decoration: none;
      font-size: 0.8rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      margin-left: 2rem;
      transition: color 0.2s;
    }
    nav a:hover { color: var(--text); }

    .hero {
      position: relative; z-index: 10;
      min-height: 88vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 4rem 2rem;
      gap: 2rem;
    }
    .hero-eyebrow {
      font-size: 0.72rem;
      letter-spacing: 0.3em;
      text-transform: uppercase;
      color: var(--accent2);
      opacity: 0;
      animation: fadeUp 0.6s 0.2s forwards;
    }
    .hero-title {
      font-family: 'Syne', sans-serif;
      font-weight: 800;
      font-size: clamp(3rem, 10vw, 8rem);
      line-height: 0.95;
      letter-spacing: -0.04em;
      opacity: 0;
      animation: fadeUp 0.7s 0.4s forwards;
    }
    .hero-title em {
      font-style: normal;
      -webkit-text-stroke: 1.5px var(--accent1);
      color: transparent;
    }
    .hero-sub {
      max-width: 520px;
      font-size: 0.88rem;
      line-height: 1.8;
      color: var(--muted);
      opacity: 0;
      animation: fadeUp 0.7s 0.6s forwards;
    }
    .btn-row {
      display: flex; gap: 1rem; flex-wrap: wrap; justify-content: center;
      opacity: 0;
      animation: fadeUp 0.7s 0.8s forwards;
    }
    .btn {
      padding: 0.75rem 2rem;
      border-radius: 2px;
      font-family: 'Space Mono', monospace;
      font-size: 0.8rem;
      cursor: pointer;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      transition: transform 0.15s, box-shadow 0.15s;
      border: none;
    }
    .btn:hover { transform: translateY(-2px); }
    .btn-primary {
      background: var(--accent1);
      color: #000;
      box-shadow: 0 0 30px rgba(255,78,205,0.4);
    }
    .btn-primary:hover { box-shadow: 0 0 50px rgba(255,78,205,0.7); }
    .btn-outline {
      background: transparent;
      color: var(--text);
      border: 1px solid var(--border);
    }
    .btn-outline:hover { border-color: var(--accent2); color: var(--accent2); }

    .orb {
      position: fixed;
      border-radius: 50%;
      filter: blur(80px);
      pointer-events: none;
      z-index: 1;
      animation: drift 14s ease-in-out infinite alternate;
    }
    .orb-1 { width: 500px; height: 500px; background: rgba(255,78,205,0.12); top: -150px; left: -100px; }
    .orb-2 { width: 400px; height: 400px; background: rgba(78,240,255,0.10); bottom: 100px; right: -100px; animation-delay: -7s; }
    .orb-3 { width: 300px; height: 300px; background: rgba(255,226,78,0.07); top: 40%; left: 50%; animation-delay: -3s; }
    @keyframes drift {
      from { transform: translate(0,0); }
      to   { transform: translate(40px, 30px); }
    }

    .section {
      position: relative; z-index: 10;
      padding: 6rem 3rem;
      max-width: 1100px;
      margin: 0 auto;
    }
    .section-label {
      font-size: 0.7rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: var(--accent3);
      margin-bottom: 1rem;
    }
    .section-title {
      font-family: 'Syne', sans-serif;
      font-weight: 700;
      font-size: clamp(1.8rem, 4vw, 3rem);
      margin-bottom: 3rem;
      letter-spacing: -0.02em;
    }
    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.5rem;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 4px;
      padding: 2rem;
      position: relative;
      overflow: hidden;
      transition: transform 0.2s, border-color 0.2s;
      cursor: default;
    }
    .card::before {
      content: '';
      position: absolute; top: 0; left: 0;
      width: 100%; height: 2px;
      background: var(--c, var(--accent1));
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.3s;
    }
    .card:hover { transform: translateY(-4px); border-color: rgba(255,255,255,0.15); }
    .card:hover::before { transform: scaleX(1); }
    .card-icon { font-size: 1.8rem; margin-bottom: 1rem; }
    .card-title { font-family: 'Syne', sans-serif; font-size: 1.1rem; font-weight: 700; margin-bottom: 0.6rem; }
    .card-desc { font-size: 0.78rem; color: var(--muted); line-height: 1.7; }

    .stats {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(160px,1fr));
      gap: 1px;
      background: var(--border);
      border: 1px solid var(--border);
      border-radius: 4px;
      overflow: hidden;
      margin-top: 5rem;
    }
    .stat { background: var(--bg); padding: 2.5rem; text-align: center; }
    .stat-num {
      font-family: 'Syne', sans-serif;
      font-size: 3rem;
      font-weight: 800;
      line-height: 1;
      background: linear-gradient(135deg, var(--accent1), var(--accent2));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .stat-label { font-size: 0.72rem; color: var(--muted); letter-spacing: 0.15em; text-transform: uppercase; margin-top: 0.5rem; }

    .terminal {
      background: #0a0a14;
      border: 1px solid var(--border);
      border-radius: 6px;
      overflow: hidden;
      margin-top: 4rem;
      font-size: 0.82rem;
    }
    .term-bar {
      background: rgba(255,255,255,0.04);
      padding: 0.7rem 1.2rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
      border-bottom: 1px solid var(--border);
    }
    .dot { width: 10px; height: 10px; border-radius: 50%; }
    .dot-r { background: #ff5f57; }
    .dot-y { background: #febc2e; }
    .dot-g { background: #28c840; }
    .term-body { padding: 1.5rem; line-height: 2; }
    .term-prompt { color: var(--accent2); }
    .term-cmd { color: var(--text); }
    .term-out { color: var(--muted); }
    .term-hl { color: var(--accent1); }
    .cursor {
      display: inline-block;
      width: 8px; height: 1em;
      background: var(--accent2);
      animation: blink 1s step-end infinite;
      vertical-align: text-bottom;
    }
    @keyframes blink { 50% { opacity: 0; } }

    footer {
      position: relative; z-index: 10;
      padding: 2rem 3rem;
      border-top: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.72rem;
      color: var(--muted);
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(20px); }
      to   { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

  <div class="stars" id="stars"></div>

  <div class="orb orb-1"></div>
  <div class="orb orb-2"></div>
  <div class="orb orb-3"></div>

  <header>
    <div class="logo">COSMOS.DEV</div>
    <nav>
      <a href="#">Inicio</a>
      <a href="#">Sobre</a>
      <a href="#">Proyectos</a>
      <a href="#">Contacto</a>
    </nav>
  </header>

  <section class="hero">
    <p class="hero-eyebrow">✦ Prueba Visual · VS Code HTML</p>
    <h1 class="hero-title">Explora el<br/><em>universo</em><br/>del código</h1>
    <p class="hero-sub">Esta página es una demostración visual completa para probar cómo se renderiza HTML en Visual Studio Code con todo su potencial.</p>
    <div class="btn-row">
      <button class="btn btn-primary" onclick="alert('¡Funcionando! 🚀')">Lanzar Demo</button>
      <button class="btn btn-outline">Ver Código</button>
    </div>
  </section>

  <div class="section">
    <p class="section-label">✦ Características</p>
    <h2 class="section-title">¿Qué incluye<br/>esta demo?</h2>
    <div class="cards">
      <div class="card" style="--c: #ff4ecd">
        <div class="card-icon">🎨</div>
        <div class="card-title">CSS Avanzado</div>
        <div class="card-desc">Variables CSS, gradientes, animaciones, glassmorphism y efectos de ruido. Totalmente moderno.</div>
      </div>
      <div class="card" style="--c: #4ef0ff">
        <div class="card-icon">⚡</div>
        <div class="card-title">JavaScript Puro</div>
        <div class="card-desc">Generación de estrellas dinámica, contadores animados e interacciones sin frameworks externos.</div>
      </div>
      <div class="card" style="--c: #ffe24e">
        <div class="card-icon">📐</div>
        <div class="card-title">Diseño Responsivo</div>
        <div class="card-desc">Grid CSS adaptable, tipografía fluida con clamp() y layout que funciona en cualquier pantalla.</div>
      </div>
      <div class="card" style="--c: #a78bfa">
        <div class="card-icon">✨</div>
        <div class="card-title">Microinteracciones</div>
        <div class="card-desc">Hover states, transiciones suaves, botones con efecto glow y animaciones de entrada escalonadas.</div>
      </div>
    </div>

    <div class="stats">
      <div class="stat"><div class="stat-num" data-target="128">0</div><div class="stat-label">Estrellas</div></div>
      <div class="stat"><div class="stat-num" data-target="42">0</div><div class="stat-label">Animaciones</div></div>
      <div class="stat"><div class="stat-num" data-target="7">0</div><div class="stat-label">Colores</div></div>
      <div class="stat"><div class="stat-num" data-target="100">0</div><div class="stat-label">% HTML Puro</div></div>
    </div>

    <div class="terminal">
      <div class="term-bar">
        <div class="dot dot-r"></div>
        <div class="dot dot-y"></div>
        <div class="dot dot-g"></div>
        <span style="font-size:0.72rem; color: var(--muted); margin-left:0.5rem;">bash — cosmos.dev</span>
      </div>
      <div class="term-body">
        <div><span class="term-prompt">cosmos@dev</span> <span style="color:var(--muted)">~</span> <span class="term-cmd">code demo.html</span></div>
        <div class="term-out">→ Abriendo en Visual Studio Code...</div>
        <div><span class="term-prompt">cosmos@dev</span> <span style="color:var(--muted)">~</span> <span class="term-cmd">open-in-browser</span></div>
        <div class="term-out">→ Servidor local en <span class="term-hl">http://127.0.0.1:5500</span></div>
        <div><span class="term-prompt">cosmos@dev</span> <span style="color:var(--muted)">~</span> <span class="term-cmd">echo "¡Todo funcionando!"</span></div>
        <div class="term-hl">¡Todo funcionando! 🚀</div>
        <div><span class="term-prompt">cosmos@dev</span> <span style="color:var(--muted)">~</span> <span class="cursor"></span></div>
      </div>
    </div>
  </div>

  <footer>
    <span>© 2026 COSMOS.DEV · Hecho con HTML puro</span>
    <span style="color:var(--accent2)">VSCode · Live Server · Chrome</span>
  </footer>

  <script>
    const starsEl = document.getElementById('stars');
    for (let i = 0; i < 130; i++) {
      const s = document.createElement('div');
      s.className = 'star';
      const size = Math.random() * 2.5 + 0.5;
      s.style.cssText = `
        width:${size}px; height:${size}px;
        top:${Math.random()*100}%; left:${Math.random()*100}%;
        --d:${(Math.random()*4+2).toFixed(1)}s;
        animation-delay:${(Math.random()*5).toFixed(1)}s;
        opacity:${Math.random()*0.5+0.1};
      `;
      starsEl.appendChild(s);
    }

    const counters = document.querySelectorAll('.stat-num');
    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          const el = entry.target;
          const target = +el.dataset.target;
          let current = 0;
          const step = target / 60;
          const timer = setInterval(() => {
            current = Math.min(current + step, target);
            el.textContent = Math.floor(current);
            if (current >= target) clearInterval(timer);
          }, 16);
          observer.unobserve(el);
        }
      });
    }, { threshold: 0.3 });
    counters.forEach(c => observer.observe(c));
  </script>
</body>
</html>
