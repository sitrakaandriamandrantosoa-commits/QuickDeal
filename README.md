<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quick Deal — On vous trouve ce qu'il vous faut</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --asphalt:#14161A;
    --titanium:#1E2128;
    --chrome:#C9CDD3;
    --fog:#F5F6F8;
    --amber:#FFB020;
    --teal:#1FA898;
    --line: rgba(201,205,211,0.14);
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--asphalt);
    color:var(--fog);
    font-family:'Inter',sans-serif;
    overflow-x:hidden;
  }
  .mono{font-family:'JetBrains Mono',monospace;}
  .display{font-family:'Space Grotesk',sans-serif;}

  /* NAV */
  nav{
    position:fixed;top:0;left:0;width:100%;z-index:50;
    display:flex;justify-content:space-between;align-items:center;
    padding:24px 6vw;
    mix-blend-mode:difference;
  }
  .logo{font-family:'Space Grotesk',sans-serif;font-weight:700;font-size:18px;letter-spacing:0.02em;}
  .logo span{color:var(--amber);}
  .navlinks{display:flex;gap:32px;font-size:13px;text-transform:uppercase;letter-spacing:0.08em;}
  .navlinks a{color:var(--chrome);text-decoration:none;}

  /* HERO */
  .hero{
    position:relative;height:100vh;width:100%;
    display:flex;flex-direction:column;justify-content:center;
    padding:0 6vw;
  }
  #scene-canvas{
    position:absolute;top:0;left:0;width:100%;height:100%;
    z-index:1; pointer-events:none;
  }
  .hero-content{position:relative;z-index:2;max-width:720px;}
  .eyebrow{
    font-family:'JetBrains Mono',monospace;
    color:var(--teal);font-size:13px;letter-spacing:0.12em;text-transform:uppercase;
    margin-bottom:20px;display:flex;gap:10px;align-items:center;
  }
  .eyebrow::before{content:'';width:24px;height:1px;background:var(--teal);}
  h1.hero-title{
    font-size:clamp(42px,7vw,92px);
    font-weight:700;line-height:0.98;letter-spacing:-0.02em;
    margin-bottom:24px;
  }
  .char{display:inline-block;opacity:0;transform:translateY(40px);}
  .hero-sub{
    font-size:18px;color:var(--chrome);max-width:460px;line-height:1.6;margin-bottom:36px;
  }
  .cta-row{display:flex;gap:16px;}
  .btn{
    position:relative;overflow:hidden;
    padding:16px 32px;border-radius:2px;font-size:14px;font-weight:600;
    text-transform:uppercase;letter-spacing:0.06em;cursor:pointer;
    border:1px solid var(--chrome);background:transparent;color:var(--fog);
    transition:border-color .3s;
  }
  .btn.primary{background:var(--amber);border-color:var(--amber);color:#151515;}
  .btn span{position:relative;z-index:2;}

  .scroll-cue{
    position:absolute;bottom:36px;left:6vw;z-index:2;
    display:flex;align-items:center;gap:10px;
    font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--chrome);letter-spacing:0.1em;
  }
  .scroll-cue .bar{width:1px;height:30px;background:var(--chrome);position:relative;overflow:hidden;}
  .scroll-cue .bar::after{content:'';position:absolute;top:0;left:0;width:100%;height:40%;background:var(--amber);animation:scrolldown 1.6s infinite;}
  @keyframes scrolldown{0%{transform:translateY(-100%);}100%{transform:translateY(250%);}}

  /* SECTIONS GENERIC */
  section{position:relative;padding:140px 6vw;z-index:2;background:var(--asphalt);}
  .kicker{
    font-family:'JetBrains Mono',monospace;color:var(--amber);font-size:13px;
    letter-spacing:0.12em;text-transform:uppercase;margin-bottom:18px;
  }
  h2{
    font-family:'Space Grotesk',sans-serif;font-weight:600;
    font-size:clamp(30px,4vw,52px);line-height:1.08;letter-spacing:-0.01em;max-width:800px;
  }
  .lede{font-size:17px;color:var(--chrome);max-width:560px;line-height:1.7;margin-top:22px;}

  /* PROBLEM */
  .problem{border-top:1px solid var(--line);}
  .problem-grid{display:grid;grid-template-columns:1.2fr 1fr;gap:60px;margin-top:60px;}
  .friction-list{display:flex;flex-direction:column;gap:0;}
  .friction-item{
    display:flex;justify-content:space-between;align-items:baseline;
    padding:22px 0;border-bottom:1px solid var(--line);
    opacity:0.3;transition:opacity .4s;
  }
  .friction-item.active{opacity:1;}
  .friction-item .num{font-family:'JetBrains Mono',monospace;color:var(--amber);font-size:13px;}
  .friction-item .txt{font-size:18px;flex:1;margin:0 20px;}

  /* SOLUTION */
  .solution{background:var(--titanium);border-top:1px solid var(--line);}
  .solution-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--line);margin-top:60px;border:1px solid var(--line);}
  .sol-card{background:var(--titanium);padding:40px 32px;transition:transform .4s ease, background .4s ease;}
  .sol-card:hover{background:#262a33;transform:translateY(-6px);}
  .sol-card .tag{font-family:'JetBrains Mono',monospace;color:var(--teal);font-size:12px;letter-spacing:0.1em;text-transform:uppercase;}
  .sol-card h3{font-family:'Space Grotesk',sans-serif;font-size:26px;margin:14px 0 12px;}
  .sol-card p{color:var(--chrome);font-size:14px;line-height:1.6;}

  /* PROOF */
  .proof{border-top:1px solid var(--line);}
  .stat-row{display:grid;grid-template-columns:repeat(3,1fr);gap:40px;margin-top:60px;}
  .stat{border-left:1px solid var(--line);padding-left:24px;}
  .stat .num{font-family:'JetBrains Mono',monospace;font-size:clamp(36px,4.5vw,64px);color:var(--fog);font-weight:700;}
  .stat .label{color:var(--chrome);font-size:13px;text-transform:uppercase;letter-spacing:0.08em;margin-top:8px;}

  /* CTA */
  .cta-section{
    border-top:1px solid var(--line);
    text-align:left;
    background:
      repeating-linear-gradient(45deg, var(--titanium) 0 18px, var(--asphalt) 18px 36px);
    background-size: 26px 26px;
    background-blend-mode:normal;
    position:relative;
  }
  .cta-section::before{content:'';position:absolute;inset:0;background:rgba(20,22,26,0.92);}
  .cta-inner{position:relative;z-index:2;}
  .cta-inner h2{max-width:640px;}
  .cta-inner .cta-row{margin-top:40px;}

  .contact-row{
    display:flex;gap:36px;margin-top:36px;padding-top:28px;
    border-top:1px solid var(--line);flex-wrap:wrap;
  }
  .contact-item{display:flex;flex-direction:column;gap:6px;}
  .contact-label{font-size:12px;color:var(--chrome);text-transform:uppercase;letter-spacing:0.08em;}
  .contact-num{
    font-size:20px;color:var(--fog);text-decoration:none;
    border-bottom:1px solid transparent;transition:border-color .3s, color .3s;
  }
  .contact-num:hover{color:var(--amber);border-color:var(--amber);}

  footer{padding:40px 6vw;border-top:1px solid var(--line);display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px;color:var(--chrome);font-size:12px;font-family:'JetBrains Mono',monospace;}
  .footer-contacts a{color:var(--chrome);text-decoration:none;}
  .footer-contacts a:hover{color:var(--amber);}
  @media (max-width:800px){
    .contact-row{gap:24px;}
  }

  @media (max-width:800px){
    .problem-grid,.solution-grid,.stat-row{grid-template-columns:1fr;}
    .solution-grid{gap:1px;}
    .stat{border-left:none;border-top:1px solid var(--line);padding-left:0;padding-top:16px;}
  }

  @media (prefers-reduced-motion: reduce){
    *{animation-duration:0.01ms !important; transition-duration:0.01ms !important;}
  }
</style>
</head>
<body>

<nav>
  <div class="logo">QUICK<span>DEAL</span></div>
  <div class="navlinks">
    <a href="#solution">Achetez</a>
    <a href="#solution">Vendez</a>
    <a href="#proof">Preuves</a>
    <a href="#cta">Contact</a>
  </div>
</nav>

<section class="hero">
  <canvas id="scene-canvas"></canvas>
  <div class="hero-content">
    <div class="eyebrow">Marketplace auto — JP · KR · DE</div>
    <h1 class="hero-title" id="hero-title">On vous trouve ce qu'il vous faut</h1>
    <p class="hero-sub">Quick Deal connecte acheteurs et vendeurs de véhicules d'occasion japonais, coréens et allemands. Une seule plateforme, un showroom qui tourne pour vous.</p>
    <div class="cta-row">
      <button class="btn primary"><span>Trouver une voiture</span></button>
      <button class="btn"><span>Vendre la mienne</span></button>
    </div>
  </div>
  <div class="scroll-cue"><div class="bar"></div>DÉFILER</div>
</section>

<section class="problem" id="problem">
  <div class="kicker">01 — Le problème</div>
  <h2>Acheter ou vendre une occasion reste une négociation à l'aveugle.</h2>
  <div class="problem-grid">
    <div class="friction-list">
      <div class="friction-item"><span class="num">A</span><span class="txt">Annonces dispersées sur dix plateformes différentes</span></div>
      <div class="friction-item"><span class="num">B</span><span class="txt">Historique du véhicule impossible à vérifier</span></div>
      <div class="friction-item"><span class="num">C</span><span class="txt">Prix qui varient sans logique claire d'une annonce à l'autre</span></div>
      <div class="friction-item"><span class="num">D</span><span class="txt">Vendeurs qui attendent des semaines pour un contact sérieux</span></div>
    </div>
    <div class="lede">Quick Deal a été pensé pour retirer ces frictions une par une : une seule recherche, une fiche véhicule claire, un contact direct entre acheteur et vendeur.</div>
  </div>
</section>

<section class="solution" id="solution">
  <div class="kicker">02 — La solution</div>
  <h2>Trois gestes. Une plateforme.</h2>
  <div class="solution-grid">
    <div class="sol-card">
      <div class="tag">Vendez</div>
      <h3>Publiez en 5 minutes</h3>
      <p>Photos, kilométrage, historique — votre annonce est visible immédiatement par des acheteurs qualifiés dans votre région.</p>
    </div>
    <div class="sol-card">
      <div class="tag">Achetez</div>
      <h3>Filtrez par marque, pas par bruit</h3>
      <p>Japonaises, coréennes, allemandes : comparez les modèles qui vous intéressent réellement, sans publicités parasites.</p>
    </div>
    <div class="sol-card">
      <div class="tag">Trouvez</div>
      <h3>Une recherche qui comprend</h3>
      <p>Budget, usage, kilométrage : Quick Deal affine les résultats à mesure que vous précisez ce que vous cherchez.</p>
    </div>
  </div>
</section>

<section class="proof" id="proof">
  <div class="kicker">03 — La preuve</div>
  <h2>Des chiffres, pas des promesses.</h2>
  <div class="stat-row">
    <div class="stat"><div class="num mono" data-count="1200">0</div><div class="label">Véhicules en ligne</div></div>
    <div class="stat"><div class="num mono" data-count="48">0</div><div class="label">Heures avant 1er contact</div></div>
    <div class="stat"><div class="num mono" data-count="3">0</div><div class="label">Zones de marques couvertes</div></div>
  </div>
</section>

<section class="cta-section" id="cta">
  <div class="cta-inner">
    <div class="kicker">04 — À vous de jouer</div>
    <h2>Votre prochaine voiture — ou votre prochain acheteur — vous attend.</h2>
    <div class="cta-row">
      <button class="btn primary"><span>Parcourir les annonces</span></button>
      <button class="btn"><span>Déposer une annonce</span></button>
    </div>
    <div class="contact-row">
      <div class="contact-item">
        <span class="contact-label">Appelez-nous</span>
        <a class="contact-num mono" href="tel:+261348016253">+261 34 80 162 53</a>
      </div>
      <div class="contact-item">
        <span class="contact-label">Ou</span>
        <a class="contact-num mono" href="tel:+261375296258">+261 37 52 962 58</a>
      </div>
    </div>
  </div>
</section>

<footer>
  <span>QUICK DEAL — 2026</span>
  <span class="footer-contacts mono">
    <a href="tel:+261348016253">+261 34 80 162 53</a> · <a href="tel:+261375296258">+261 37 52 962 58</a>
  </span>
  <span>On vous trouve ce qu'il vous faut</span>
</footer>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
<script>
gsap.registerPlugin(ScrollTrigger);

/* ---------- Character reveal on hero title ---------- */
const titleEl = document.getElementById('hero-title');
const words = titleEl.textContent.split(' ');
titleEl.innerHTML = words.map(w => `<span style="display:inline-block;white-space:nowrap;">${w.split('').map(c=>`<span class="char">${c}</span>`).join('')}&nbsp;</span>`).join('');
gsap.to('.char', {
  opacity:1, y:0, duration:0.7, ease:'power3.out',
  stagger:0.018, delay:0.3
});
gsap.from('.eyebrow, .hero-sub, .cta-row', {
  opacity:0, y:20, duration:0.8, ease:'power2.out', stagger:0.12, delay:0.9
});

/* ---------- Magnetic buttons ---------- */
document.querySelectorAll('.btn').forEach(btn=>{
  btn.addEventListener('mousemove', e=>{
    const r = btn.getBoundingClientRect();
    const x = e.clientX - r.left - r.width/2;
    const y = e.clientY - r.top - r.height/2;
    gsap.to(btn, {x:x*0.25, y:y*0.4, duration:0.4, ease:'power2.out'});
  });
  btn.addEventListener('mouseleave', ()=> gsap.to(btn, {x:0, y:0, duration:0.5, ease:'elastic.out(1,0.4)'}));
});

/* ---------- Friction list stepper ---------- */
gsap.utils.toArray('.friction-item').forEach(item=>{
  ScrollTrigger.create({
    trigger:item, start:'top 70%', end:'bottom 40%',
    onEnter:()=>item.classList.add('active'),
    onEnterBack:()=>item.classList.add('active')
  });
});

/* ---------- Stat counters ---------- */
gsap.utils.toArray('.stat .num').forEach(el=>{
  const target = +el.dataset.count;
  ScrollTrigger.create({
    trigger: el, start:'top 85%', once:true,
    onEnter:()=>{
      let obj = {v:0};
      gsap.to(obj, {v:target, duration:1.6, ease:'power2.out',
        onUpdate:()=> el.textContent = Math.round(obj.v).toLocaleString('fr-FR')
      });
    }
  });
});

/* ---------- Section fade-ins ---------- */
gsap.utils.toArray('section').forEach(sec=>{
  gsap.from(sec.querySelectorAll('h2, .kicker, .lede'), {
    opacity:0, y:30, duration:0.9, ease:'power2.out', stagger:0.08,
    scrollTrigger:{trigger:sec, start:'top 75%'}
  });
});
gsap.utils.toArray('.sol-card').forEach((card,i)=>{
  gsap.from(card, {
    opacity:0, y:40, duration:0.8, ease:'power2.out', delay:i*0.08,
    scrollTrigger:{trigger:card, start:'top 85%'}
  });
});

/* ================= THREE.JS — Turntable low-poly car ================= */
const canvas = document.getElementById('scene-canvas');
const renderer = new THREE.WebGLRenderer({canvas, alpha:true, antialias:true});
renderer.setPixelRatio(Math.min(window.devicePixelRatio,2));
renderer.setSize(window.innerWidth, window.innerHeight);

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(38, window.innerWidth/window.innerHeight, 0.1, 100);
camera.position.set(0, 1.6, 9);
camera.lookAt(0,0.4,0);

/* lighting: cinematic, cool key + amber rim */
const key = new THREE.DirectionalLight(0xC9CDD3, 1.1);
key.position.set(-4,5,3);
scene.add(key);
const rim = new THREE.DirectionalLight(0xFFB020, 1.4);
rim.position.set(5,2,-4);
scene.add(rim);
const amb = new THREE.AmbientLight(0x1e2128, 1.2);
scene.add(amb);

/* floor grid - "showroom" ground */
const grid = new THREE.GridHelper(30, 30, 0x2a2f38, 0x1c1f26);
grid.position.y = -1.05;
scene.add(grid);

/* --- procedural low-poly car built from primitives --- */
const carGroup = new THREE.Group();
const bodyMat = new THREE.MeshStandardMaterial({color:0x2a2e36, metalness:0.6, roughness:0.35});
const glassMat = new THREE.MeshStandardMaterial({color:0x1FA898, metalness:0.2, roughness:0.1, transparent:true, opacity:0.55});
const wheelMat = new THREE.MeshStandardMaterial({color:0x0e0f12, metalness:0.4, roughness:0.6});
const trimMat = new THREE.MeshStandardMaterial({color:0xFFB020, metalness:0.7, roughness:0.3});

const lowerBody = new THREE.Mesh(new THREE.BoxGeometry(3.6,0.7,1.6), bodyMat);
lowerBody.position.y = -0.35;
carGroup.add(lowerBody);

const cabin = new THREE.Mesh(new THREE.BoxGeometry(2.0,0.55,1.45), glassMat);
cabin.position.set(-0.2,0.28,0);
carGroup.add(cabin);

const hood = new THREE.Mesh(new THREE.BoxGeometry(1.1,0.18,1.55), bodyMat);
hood.position.set(1.5,-0.02,0);
carGroup.add(hood);

const trimStripe = new THREE.Mesh(new THREE.BoxGeometry(3.62,0.06,1.62), trimMat);
trimStripe.position.y = -0.02;
carGroup.add(trimStripe);

const wheelGeo = new THREE.CylinderGeometry(0.42,0.42,0.32,16);
[[1.3,-0.75,0.85],[1.3,-0.75,-0.85],[-1.3,-0.75,0.85],[-1.3,-0.75,-0.85]].forEach(p=>{
  const w = new THREE.Mesh(wheelGeo, wheelMat);
  w.rotation.z = Math.PI/2;
  w.position.set(...p);
  carGroup.add(w);
});

carGroup.position.y = 0.3;
scene.add(carGroup);

function onResize(){
  camera.aspect = window.innerWidth/window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
}
window.addEventListener('resize', onResize);

/* idle rotation + cursor-reactive tilt */
let targetRotY = 0, mouseX = 0;
window.addEventListener('mousemove', e=>{
  mouseX = (e.clientX / window.innerWidth - 0.5);
});

/* scroll-driven camera dolly through hero -> problem section */
ScrollTrigger.create({
  trigger:'.hero', start:'top top', end:'bottom top', scrub:1,
  onUpdate: self=>{
    const p = self.progress;
    camera.position.z = 9 - p*4.5;
    camera.position.y = 1.6 - p*0.9;
    carGroup.position.x = p*1.4;
    canvas.style.opacity = 1 - p*0.9;
  }
});

let clock = new THREE.Clock();
function animate(){
  requestAnimationFrame(animate);
  const t = clock.getElapsedTime();
  targetRotY += 0.003;
  carGroup.rotation.y = targetRotY + mouseX*0.5;
  carGroup.position.y = 0.3 + Math.sin(t*0.6)*0.03;
  renderer.render(scene, camera);
}
animate();
</script>
</body>
</html>
