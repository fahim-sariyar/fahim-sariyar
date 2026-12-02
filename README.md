<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fahim Sariyar Shovon — Frontend Developer</title>
<meta name="description" content="Portfolio of Fahim Sariyar Shovon — frontend developer building cinematic, motion-rich web experiences with HTML, CSS, JavaScript, GSAP and Three.js.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0d0e16; --bg2:#131522; --card:#171a2a; --line:#262a40;
    --text:#e8e9f3; --muted:#9a9db5;
    --cyan:#22d3ee; --pink:#f472b6; --violet:#a78bfa; --green:#34d399;
    --grad:linear-gradient(120deg,var(--cyan),var(--violet) 50%,var(--pink));
    --radius:18px;
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{font-family:'Space Grotesk',system-ui,sans-serif;background:var(--bg);color:var(--text);line-height:1.6;overflow-x:hidden}
  a{color:inherit;text-decoration:none}
  .mono{font-family:'JetBrains Mono',monospace}
  .wrap{max-width:1120px;margin:0 auto;padding:0 24px}

  /* background glow */
  body::before{content:"";position:fixed;inset:0;z-index:-1;
    background:radial-gradient(600px 400px at 10% 0%,rgba(34,211,238,.12),transparent 60%),
               radial-gradient(600px 400px at 90% 20%,rgba(244,114,182,.10),transparent 60%),
               radial-gradient(700px 500px at 50% 100%,rgba(167,139,250,.10),transparent 60%);}

  /* nav */
  nav{position:sticky;top:0;z-index:50;backdrop-filter:blur(14px);background:rgba(13,14,22,.72);border-bottom:1px solid var(--line)}
  nav .wrap{display:flex;align-items:center;justify-content:space-between;height:64px}
  .logo{font-weight:700;font-size:1.15rem}
  .logo span{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}
  .links{display:flex;gap:28px;font-size:.92rem;color:var(--muted)}
  .links a:hover{color:var(--text)}
  .menu-btn{display:none;background:none;border:1px solid var(--line);color:var(--text);border-radius:10px;padding:6px 10px;cursor:pointer}

  /* hero */
  .hero{min-height:calc(100vh - 64px);display:grid;place-items:center;text-align:center;padding:80px 0}
  .badge{display:inline-flex;align-items:center;gap:8px;padding:6px 14px;border:1px solid var(--line);border-radius:999px;font-size:.82rem;color:var(--muted);background:var(--bg2)}
  .dot{width:8px;height:8px;border-radius:50%;background:var(--green);box-shadow:0 0 10px var(--green);animation:pulse 2s infinite}
  @keyframes pulse{50%{opacity:.4}}
  .hero h1{font-size:clamp(2.6rem,7vw,5.2rem);line-height:1.05;margin:22px 0 14px;letter-spacing:-.02em}
  .hero h1 .g{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}
  .role{font-size:clamp(1.05rem,2.4vw,1.4rem);color:var(--muted);min-height:2em}
  .role b{color:var(--cyan);font-weight:500}
  .caret{display:inline-block;width:2px;height:1.1em;background:var(--cyan);vertical-align:-3px;margin-left:3px;animation:blink 1s steps(1) infinite}
  @keyframes blink{50%{opacity:0}}
  .cta{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;margin-top:34px}
  .btn{padding:13px 26px;border-radius:12px;font-weight:600;font-size:.95rem;transition:.25s}
  .btn.primary{background:var(--grad);color:#0d0e16}
  .btn.primary:hover{transform:translateY(-2px);box-shadow:0 10px 30px rgba(167,139,250,.35)}
  .btn.ghost{border:1px solid var(--line);background:var(--bg2)}
  .btn.ghost:hover{border-color:var(--violet)}

  /* sections */
  section{padding:96px 0}
  .eyebrow{font-family:'JetBrains Mono',monospace;color:var(--cyan);font-size:.85rem;letter-spacing:.08em}
  h2{font-size:clamp(1.8rem,4vw,2.6rem);margin:8px 0 40px;letter-spacing:-.01em}
  .card{background:var(--card);border:1px solid var(--line);border-radius:var(--radius);padding:28px;transition:.3s}
  .card:hover{border-color:#3a3f60}

  /* about */
  .about{display:grid;grid-template-columns:1fr 1fr;gap:22px}
  .about h3{font-size:1.2rem;margin-bottom:12px;display:flex;align-items:center;gap:10px}
  .about p{color:var(--muted)}
  .about ul{list-style:none;margin-top:16px;display:grid;gap:10px}
  .about li{display:flex;gap:10px;color:var(--muted)}
  .about li::before{content:"▹";color:var(--pink)}

  /* stack */
  .stack{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:16px}
  .tech{display:flex;flex-direction:column;align-items:center;gap:12px;padding:26px 16px;text-align:center}
  .tech:hover{transform:translateY(-4px)}
  .tech .ic{width:52px;height:52px;border-radius:14px;display:grid;place-items:center;font-weight:700;font-size:1.05rem}
  .tech small{color:var(--muted);font-size:.78rem}

  /* id + dashboard */
  .dash{display:grid;grid-template-columns:340px 1fr;gap:22px}
  .idcard{position:relative;overflow:hidden;background:linear-gradient(160deg,#1b1f35,#141627)}
  .idcard::after{content:"";position:absolute;top:-60px;right:-60px;width:180px;height:180px;border-radius:50%;background:var(--grad);opacity:.25;filter:blur(30px)}
  .avatar{width:84px;height:84px;border-radius:20px;background:var(--grad);display:grid;place-items:center;font-size:1.9rem;font-weight:700;color:#0d0e16;margin-bottom:18px}
  .idcard h3{font-size:1.3rem}
  .idcard .sub{color:var(--muted);font-size:.9rem}
  .idrow{display:flex;justify-content:space-between;padding:10px 0;border-bottom:1px dashed var(--line);font-size:.86rem}
  .idrow:last-of-type{border:none}
  .idrow span:first-child{color:var(--muted)}
  .idrows{margin-top:20px}
  .barcode{margin-top:18px;height:34px;background:repeating-linear-gradient(90deg,var(--text) 0 2px,transparent 2px 5px,var(--text) 5px 6px,transparent 6px 9px);opacity:.35;border-radius:4px}
  .stats{display:grid;grid-template-columns:repeat(2,1fr);gap:16px}
  .stat .num{font-size:2.4rem;font-weight:700;line-height:1}
  .stat .lbl{color:var(--muted);font-size:.88rem;margin-top:6px}
  .stat.wide{grid-column:1/-1}
  .bars{display:grid;gap:12px;margin-top:14px}
  .bar{display:grid;grid-template-columns:110px 1fr 44px;align-items:center;gap:12px;font-size:.84rem}
  .track{height:8px;background:var(--bg2);border-radius:99px;overflow:hidden}
  .fill{height:100%;border-radius:99px;width:0;transition:width 1.4s cubic-bezier(.2,.8,.2,1)}

  /* projects */
  .projects{display:grid;grid-template-columns:repeat(auto-fill,minmax(320px,1fr));gap:20px}
  .proj{display:flex;flex-direction:column;gap:14px;position:relative}
  .proj:hover{transform:translateY(-5px);box-shadow:0 18px 40px rgba(0,0,0,.35)}
  .proj .top{display:flex;justify-content:space-between;align-items:center}
  .proj .folder{font-size:1.6rem}
  .stars{font-size:.85rem;color:#fbbf24;font-family:'JetBrains Mono',monospace}
  .proj h3{font-size:1.15rem}
  .proj p{color:var(--muted);font-size:.93rem;flex:1}
  .tags{display:flex;flex-wrap:wrap;gap:8px}
  .tag{font-family:'JetBrains Mono',monospace;font-size:.74rem;padding:4px 10px;border-radius:8px;background:var(--bg2);border:1px solid var(--line);color:var(--cyan)}
  .proj .arrow{position:absolute;top:28px;right:72px;opacity:0;transition:.25s;color:var(--pink)}
  .proj:hover .arrow{opacity:1;right:78px}
  .proj.featured{grid-column:span 2;background:linear-gradient(135deg,rgba(34,211,238,.08),rgba(244,114,182,.08)),var(--card)}
  .proj.featured .flag{font-size:.75rem;color:var(--pink);font-family:'JetBrains Mono',monospace}

  /* contributions */
  .contrib{text-align:center}
  .contrib img{width:100%;max-width:900px;filter:hue-rotate(0deg);border-radius:12px;background:#fff;padding:14px}
  .contrib p{color:var(--muted);margin-bottom:24px}

  /* connect */
  .connect{text-align:center;padding:56px 28px}
  .connect h2{margin-bottom:12px}
  .connect p{color:var(--muted);max-width:520px;margin:0 auto 30px}
  .socials{display:flex;justify-content:center;flex-wrap:wrap;gap:14px}
  .soc{display:flex;align-items:center;gap:10px;padding:12px 22px;border-radius:12px;font-weight:600;color:#0d0e16;transition:.25s}
  .soc:hover{transform:translateY(-3px);filter:brightness(1.1)}
  .soc svg{width:18px;height:18px}

  footer{border-top:1px solid var(--line);padding:30px 0;text-align:center;color:var(--muted);font-size:.88rem}
  footer img{margin-top:12px}

  /* reveal */
  .reveal{opacity:0;transform:translateY(26px);transition:opacity .8s ease,transform .8s ease}
  .reveal.in{opacity:1;transform:none}

  @media (max-width:860px){
    .about,.dash{grid-template-columns:1fr}
    .proj.featured{grid-column:auto}
    .links{display:none;position:absolute;top:64px;left:0;right:0;flex-direction:column;gap:0;background:var(--bg);border-bottom:1px solid var(--line)}
    .links.open{display:flex}
    .links a{padding:14px 24px;border-top:1px solid var(--line)}
    .menu-btn{display:block}
  }
  @media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}.reveal{opacity:1;transform:none}}
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <a href="#top" class="logo">fahim<span>.dev</span></a>
    <button class="menu-btn" aria-label="Menu" onclick="document.querySelector('.links').classList.toggle('open')">☰</button>
    <div class="links">
      <a href="#about">About</a>
      <a href="#stack">Stack</a>
      <a href="#dashboard">Dashboard</a>
      <a href="#projects">Projects</a>
      <a href="#connect">Contact</a>
    </div>
  </div>
</nav>

<!-- HERO -->
<header class="hero" id="top">
  <div class="wrap">
    <span class="badge"><span class="dot"></span> Open to internships &amp; freelance work</span>
    <h1>Hi, I'm <span class="g">Fahim Sariyar</span><br>Shovon</h1>
    <p class="role">I build <b id="typed"></b><span class="caret"></span></p>
    <div class="cta">
      <a href="#projects" class="btn primary">View my work</a>
      <a href="mailto:fahim.k4.it@gmail.com" class="btn ghost">Get in touch</a>
    </div>
  </div>
</header>

<!-- ABOUT -->
<section id="about">
  <div class="wrap">
    <p class="eyebrow">01 // ABOUT</p>
    <h2>Code with a cinematic touch</h2>
    <div class="about">
      <div class="card reveal">
        <h3>👨‍💻 What I build</h3>
        <p>I'm a frontend developer and CSE student at BUBT who loves turning static pages into stories. My work focuses on scroll-driven animation, bold storytelling layouts and immersive 3D on the web.</p>
        <ul>
          <li>Awwwards-style scroll experiences with GSAP</li>
          <li>Cinematic character &amp; landing pages</li>
          <li>3D web scenes with Three.js and TypeScript</li>
          <li>Responsive, pixel-careful UI</li>
        </ul>
      </div>
      <div class="card reveal">
        <h3>🚀 How I work</h3>
        <p>Every build starts with a feeling I want the visitor to have — then I design the motion, timing and layout to deliver it.</p>
        <ul>
          <li>Motion first: animation that serves the story</li>
          <li>Clean, readable HTML, CSS &amp; JavaScript</li>
          <li>Performance-aware effects that still feel smooth</li>
          <li>Always learning, always building</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- STACK -->
<section id="stack">
  <div class="wrap">
    <p class="eyebrow">02 // TECH STACK</p>
    <h2>Tools I build with</h2>
    <div class="stack">
      <div class="card tech reveal"><div class="ic" style="background:#e34f26">H5</div>HTML5<small>Semantic markup</small></div>
      <div class="card tech reveal"><div class="ic" style="background:#1572b6">C3</div>CSS3<small>Layout &amp; animation</small></div>
      <div class="card tech reveal"><div class="ic" style="background:#f7df1e;color:#111">JS</div>JavaScript<small>Interactivity</small></div>
      <div class="card tech reveal"><div class="ic" style="background:#3178c6">TS</div>TypeScript<small>Typed builds</small></div>
      <div class="card tech reveal"><div class="ic" style="background:#88ce02;color:#111">GS</div>GSAP<small>Scroll &amp; motion</small></div>
      <div class="card tech reveal"><div class="ic" style="background:#fff;color:#111">3D</div>Three.js<small>WebGL scenes</small></div>
      <div class="card tech reveal"><div class="ic" style="background:#24292f;border:1px solid #444">Git</div>Git &amp; GitHub<small>Version control</small></div>
    </div>
  </div>
</section>

<!-- ID + DASHBOARD -->
<section id="dashboard">
  <div class="wrap">
    <p class="eyebrow">03 // DEVELOPER ID</p>
    <h2>At a glance</h2>
    <div class="dash">
      <div class="card idcard reveal">
        <div class="avatar">FS</div>
        <h3>Fahim Sariyar Shovon</h3>
        <p class="sub">Frontend Developer</p>
        <div class="idrows mono">
          <div class="idrow"><span>Study</span><span>CSE · BUBT</span></div>
          <div class="idrow"><span>Focus</span><span>Motion &amp; 3D web</span></div>
          <div class="idrow"><span>GitHub</span><span>@fahim-sariyar</span></div>
          <div class="idrow"><span>Status</span><span style="color:var(--green)">● Available</span></div>
        </div>
        <div class="barcode"></div>
      </div>
      <div class="stats">
        <div class="card stat reveal"><div class="num" data-count="6">0</div><div class="lbl">Featured builds</div></div>
        <div class="card stat reveal"><div class="num" data-count="54">0</div><div class="lbl">GitHub stars earned</div></div>
        <div class="card stat wide reveal">
          <div class="lbl" style="margin:0">Languages across featured builds</div>
          <div class="bars">
            <div class="bar"><span>HTML / CSS</span><div class="track"><div class="fill" data-w="83" style="background:var(--pink)"></div></div><span class="mono">5/6</span></div>
            <div class="bar"><span>JavaScript</span><div class="track"><div class="fill" data-w="67" style="background:var(--cyan)"></div></div><span class="mono">4/6</span></div>
            <div class="bar"><span>GSAP</span><div class="track"><div class="fill" data-w="17" style="background:var(--green)"></div></div><span class="mono">1/6</span></div>
            <div class="bar"><span>TS + Three.js</span><div class="track"><div class="fill" data-w="17" style="background:var(--violet)"></div></div><span class="mono">1/6</span></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="wrap">
    <p class="eyebrow">04 // FEATURED BUILDS</p>
    <h2>Things I've made</h2>
    <div class="projects">
      <a class="card proj featured reveal" href="https://github.com/fahim-sariyar/Emotional_Dairy" target="_blank" rel="noopener">
        <div class="top"><span class="flag">★ FEATURED</span><span class="stars">⭐ 25</span></div>
        <h3>Emotional Diary</h3>
        <p>An Awwwards-style scroll experience built around a dramatic thunder-crack transformation — every scroll step drives the story forward.</p>
        <div class="tags"><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JS</span><span class="tag">GSAP</span></div>
        <span class="arrow">↗</span>
      </a>
      <a class="card proj reveal" href="https://github.com/fahim-sariyar" target="_blank" rel="noopener">
        <div class="top"><span class="folder">⚔️</span><span class="stars">⭐ 9</span></div>
        <h3>Zoro — King of Hell</h3>
        <p>Cinematic character landing page with bold typography and atmospheric motion.</p>
        <div class="tags"><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JS</span></div>
        <span class="arrow">↗</span>
      </a>
      <a class="card proj reveal" href="https://github.com/fahim-sariyar" target="_blank" rel="noopener">
        <div class="top"><span class="folder">🌙</span><span class="stars">⭐ 8</span></div>
        <h3>Demon Slayer — Yoriichi &amp; Kokushibo</h3>
        <p>Split-screen duel storytelling that plays two characters against each other.</p>
        <div class="tags"><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JS</span></div>
        <span class="arrow">↗</span>
      </a>
      <a class="card proj reveal" href="https://github.com/fahim-sariyar" target="_blank" rel="noopener">
        <div class="top"><span class="folder">🔥</span><span class="stars">⭐ 8</span></div>
        <h3>JJK — Sukuna</h3>
        <p>A motion-heavy fan experience with layered animation and dark visual tone.</p>
        <div class="tags"><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JS</span></div>
        <span class="arrow">↗</span>
      </a>
      <a class="card proj reveal" href="https://github.com/fahim-sariyar" target="_blank" rel="noopener">
        <div class="top"><span class="folder">🏴‍☠️</span><span class="stars">⭐ 2</span></div>
        <h3>One Piece 3D Website</h3>
        <p>An interactive 3D web experience rendered in the browser with WebGL.</p>
        <div class="tags"><span class="tag">TypeScript</span><span class="tag">Three.js</span></div>
        <span class="arrow">↗</span>
      </a>
      <a class="card proj reveal" href="https://github.com/fahim-sariyar" target="_blank" rel="noopener">
        <div class="top"><span class="folder">💥</span><span class="stars">⭐ 2</span></div>
        <h3>Impact</h3>
        <p>A clean, fully responsive landing page build.</p>
        <div class="tags"><span class="tag">HTML</span><span class="tag">CSS</span></div>
        <span class="arrow">↗</span>
      </a>
    </div>
  </div>
</section>

<!-- CONTRIBUTIONS -->
<section class="contrib">
  <div class="wrap">
    <p class="eyebrow">05 // CONTRIBUTIONS</p>
    <h2 style="margin-bottom:10px">My contribution city</h2>
    <p>Every commit builds another tower.</p>
    <img class="reveal" src="https://ghchart.rshah.org/a78bfa/fahim-sariyar" alt="GitHub contribution chart for fahim-sariyar" loading="lazy">
  </div>
</section>

<!-- CONNECT -->
<section id="connect">
  <div class="wrap">
    <div class="card connect reveal">
      <p class="eyebrow">06 // CONTACT</p>
      <h2>Let's build something together</h2>
      <p>Have an idea, a project or an internship opening? My inbox is always open.</p>
      <div class="socials">
        <a class="soc" style="background:var(--cyan)" href="https://github.com/fahim-sariyar" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 .5a12 12 0 0 0-3.8 23.4c.6.1.8-.3.8-.6v-2c-3.3.7-4-1.6-4-1.6-.6-1.4-1.4-1.8-1.4-1.8-1-.7.1-.7.1-.7 1.2.1 1.8 1.2 1.8 1.2 1 1.8 2.8 1.3 3.5 1 .1-.8.4-1.3.7-1.6-2.7-.3-5.5-1.3-5.5-6 0-1.2.5-2.3 1.2-3.1-.1-.4-.5-1.6.1-3.2 0 0 1-.3 3.3 1.2a11.5 11.5 0 0 1 6 0C17.3 4.6 18.3 5 18.3 5c.7 1.6.2 2.8.1 3.2.8.8 1.2 1.9 1.2 3.1 0 4.6-2.8 5.6-5.5 5.9.4.4.8 1.1.8 2.2v3.3c0 .3.2.7.8.6A12 12 0 0 0 12 .5Z"/></svg>GitHub</a>
        <a class="soc" style="background:var(--pink)" href="mailto:fahim.k4.it@gmail.com">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="m2 6 10 7 10-7"/></svg>Email</a>
        <a class="soc" style="background:var(--violet)" href="https://www.instagram.com/fahim.sariyar" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor"/></svg>Instagram</a>
        <a class="soc" style="background:var(--green)" href="https://www.threads.net/@fahim.sariyar" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M16.5 11.5c-.5-3-2.5-4-4.5-4-2.8 0-4.5 2-4.5 4.5S9.2 16.5 12 16.5c3 0 5-1.8 5-4.5 0-4-3-7-6.5-7A7.5 7.5 0 0 0 3 12.5 8 8 0 0 0 11 21c4 0 7-2 8.5-5"/></svg>Threads</a>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="wrap">
    <p><strong>Always learning, always building.</strong> 💜</p>
    <p>© <span id="yr"></span> Fahim Sariyar Shovon</p>
    <img src="https://komarev.com/ghpvc/?username=fahim-sariyar&color=a78bfa&style=flat-square&label=PROFILE+VIEWS" alt="Profile views">
  </div>
</footer>

<script>
  // typing effect
  const words=["cinematic web experiences.","scroll-driven stories.","3D worlds with Three.js.","motion with GSAP."];
  const el=document.getElementById('typed');let w=0,c=0,del=false;
  (function type(){
    const word=words[w];
    el.textContent=word.slice(0,c);
    if(!del&&c<word.length)c++;
    else if(del&&c>0)c--;
    else if(!del){del=true;return setTimeout(type,1500);}
    else{del=false;w=(w+1)%words.length;}
    setTimeout(type,del?35:70);
  })();

  // reveal + counters + bars
  const io=new IntersectionObserver(es=>es.forEach(e=>{
    if(!e.isIntersecting)return;
    e.target.classList.add('in');
    e.target.querySelectorAll('[data-count]').forEach(n=>{
      const end=+n.dataset.count;let v=0;const step=Math.max(1,Math.ceil(end/40));
      const t=setInterval(()=>{v=Math.min(end,v+step);n.textContent=v;if(v>=end)clearInterval(t)},30);
    });
    e.target.querySelectorAll('.fill').forEach(f=>f.style.width=f.dataset.w+'%');
    io.unobserve(e.target);
  }),{threshold:.15});
  document.querySelectorAll('.reveal').forEach(r=>io.observe(r));

  document.querySelectorAll('.links a').forEach(a=>a.onclick=()=>document.querySelector('.links').classList.remove('open'));
  document.getElementById('yr').textContent=new Date().getFullYear();
</script>
</body>
</html>
