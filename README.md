<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Venu — Strategic AI Consulting & Technical Systems">
  <title>Venu | AI Systems That Scale</title>
  
  <link rel="stylesheet" href="https://api.fontshare.com/v2/css?f[]=satoshi@700,600,500&f[]=general-sans@400,500,600&display=swap">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
  
  <style>
    :root {
      --bg: #F8F9FA;
      --text: #0F172A;
      --accent: #3B82F6;
      --accent-dark: #1E40AF;
      --gray: #64748B;
    }
    
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #0A0F1C;
        --text: #F8FAFC;
      }
    }

    * { margin:0; padding:0; box-sizing:border-box; }
    body {
      background: var(--bg);
      color: var(--text);
      font-family: 'General Sans', 'Inter', system-ui, sans-serif;
      line-height: 1.65;
      overflow-x: hidden;
    }

    .container { max-width: 1280px; margin: 0 auto; padding: 0 2rem; }

    /* Navigation */
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 1000;
      padding: 1.5rem 0;
      transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    }
    nav.scrolled {
      background: rgba(255,255,255,0.95);
      backdrop-filter: blur(20px);
      padding: 1rem 0;
      box-shadow: 0 4px 20px rgba(0,0,0,0.08);
    }
    @media (prefers-color-scheme: dark) {
      nav.scrolled { background: rgba(10,15,28,0.95); }
    }

    /* Hero */
    #hero {
      min-height: 100vh;
      display: grid;
      align-items: center;
      position: relative;
      overflow: hidden;
    }
    
    .hero-bg {
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at 30% 20%, rgba(59,130,246,0.15), transparent 50%),
                  radial-gradient(circle at 70% 80%, rgba(147,51,234,0.1), transparent 50%);
      z-index: -1;
    }

    h1 {
      font-family: 'Satoshi', sans-serif;
      font-size: clamp(3.2rem, 8vw, 5.5rem);
      font-weight: 700;
      line-height: 1.0;
      letter-spacing: -0.055em;
      margin-bottom: 1.5rem;
    }

    .hero-text {
      font-size: 1.45rem;
      max-width: 620px;
      opacity: 0.9;
      margin-bottom: 3rem;
    }

    .btn {
      padding: 1.25rem 3rem;
      font-size: 1.15rem;
      font-weight: 600;
      border-radius: 9999px;
      background: var(--accent);
      color: white;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 12px;
      transition: all 0.4s cubic-bezier(0.4, 0.0, 0.2, 1);
      box-shadow: 0 10px 30px -10px var(--accent);
    }
    .btn:hover {
      transform: scale(1.05) translateY(-4px);
      box-shadow: 0 20px 40px -10px var(--accent);
    }

    /* Work */
    .section-header {
      font-size: 0.95rem;
      font-weight: 700;
      letter-spacing: 0.125em;
      text-transform: uppercase;
      opacity: 0.6;
      margin-bottom: 3rem;
    }

    .projects {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(420px, 1fr));
      gap: 3rem;
    }

    .project {
      border-radius: 24px;
      overflow: hidden;
      background: white;
      box-shadow: 0 10px 30px rgba(0,0,0,0.08);
      transition: all 0.5s cubic-bezier(0.4, 0.0, 0.2, 1);
    }
    @media (prefers-color-scheme: dark) {
      .project { background: #111827; }
    }

    .project:hover {
      transform: translateY(-12px);
      box-shadow: 0 30px 60px rgba(0,0,0,0.15);
    }

    .project-img {
      height: 320px;
      background: linear-gradient(135deg, #64748B, #334155);
      position: relative;
    }

    .project-content {
      padding: 2rem;
    }

    /* Final CTA */
    #cta {
      background: linear-gradient(135deg, #1E3A8A, #312E81);
      color: white;
      text-align: center;
      padding: 6rem 2rem;
      border-radius: 32px;
      margin: 6rem auto;
    }
  </style>
</head>
<body>

  <nav id="nav">
    <div class="container" style="display:flex; justify-content:space-between; align-items:center;">
      <a href="#" style="font-family:Satoshi; font-size:1.5rem; font-weight:700; letter-spacing:-0.04em;">Venu</a>
      <div style="display:flex; gap:2.5rem; font-weight:500;">
        <a href="#work">Work</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </div>
    </div>
  </nav>

  <section id="hero">
    <div class="hero-bg"></div>
    <div class="container">
      <h1>Systems that think.<br>Brands that win.</h1>
      <p class="hero-text">I design and build AI-powered technical systems for ambitious companies that want to move faster and operate smarter.</p>
      <a href="mailto:you@email.com" class="btn">Let's Build Something →</a>
    </div>
  </section>

  <!-- Add more sections here: Services, Process, Testimonials, etc. -->

  <footer style="text-align:center; padding:4rem 0; opacity:0.6; font-size:0.95rem;">
    © 2026 Venu • Handcrafted with precision
  </footer>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
  <script>
    gsap.registerPlugin(ScrollTrigger);

    // Nav scroll effect
    window.addEventListener('scroll', () => {
      document.getElementById('nav').classList.toggle('scrolled', window.scrollY > 50);
    });

    // Fade in animations
    gsap.from("h1", { y: 60, opacity: 0, duration: 1.2, ease: "power3.out" });
    gsap.from(".hero-text", { y: 40, opacity: 0, duration: 1, delay: 0.4, ease: "power3.out" });
    gsap.from(".btn", { y: 30, opacity: 0, duration: 1, delay: 0.8 });
  </script>
</body>
</html>
